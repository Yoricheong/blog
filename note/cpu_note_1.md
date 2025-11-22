# 1. 容器 cpuset：把线程“关进合适的 CPU 房间”

容器的 cpuset（例如 `docker run --cpuset-cpus="2-5"`）并不是限制 CPU 使用率，而是告诉调度器：
**容器内所有线程只能在某些固定 CPU 上运行**。

这对性能的意义在于两点：

### （1）减少 CPU migrations

线程从 CPU0 跑到 CPU17，L1/L2 cache、部分 TLB、甚至 NUMA 本地内存都会不命中。一次 migration 带来的 cache 全量丢失成本通常在 **几十微秒级**，高并发时会造成 tail latency（P99/P999）明显变差。

绑定后，线程不会乱跑，cache 热度持续保持。

### （2）减少 NUMA 访问跨节点

如果线程在 node0，但数据页在 node1，会触发跨 NUMA 读写，延迟上升约 **30%–50%**。

容器 cpuset 将所有线程限制在同一个 NUMA node，也避免了跨 node。

### 实际效果

大规模实践中（例如 TikTok/Meta 公开的案例），cpuset 在高 QPS 场景能降低：

* **LLC miss** 降低 15–30%
* **context switch** 降低 10–25%
* **tail latency** 改善 5–20%

### Java 场景注意点

JVM 本身有 GC、JIT、G1 SATB、编译线程……大量后台线程不固定 CPU 会导致 cache 抖动。
建议搭配：

```
-XX:+UseNUMA
-XX:+AlwaysPreTouch
-XX:+UseG1GC
taskset / cset
```

使 GC 与应用线程都稳定在同一个 NUMA 区域。

---

# 2. 多队列网卡 + RPS/XPS：减少内核中断在 CPU 上乱跳

这是网络栈性能的核心抓手，Redis/Nginx 特别受益，因为它们 IO 密集，内核网络栈成本高。

### 多队列网卡（RSS）

现代网卡有多个 receive queue。
每个 queue 会绑定到某个 CPU 核（或者某个 NUMA node），因此：
**同一个连接的数据包始终落到同一个队列、同一个 CPU 上处理**。

这意味着：

* 收包 → softirq → 应用线程，路径稳定
* 不会发生“包在 CPU9 收，用户态在 CPU16 处理”的 cache mismatch
* Linux 的 RFS/RPS 机制可以进一步根据 socket 分配最合适 CPU

### RPS/XPS

* **RPS (Receive Packet Steering)**：决定某个 socket 的接收处理应该由哪个 CPU 执行
* **XPS (Transmit Packet Steering)**：使发送路径跟线程所在 CPU 对齐

效果是：

**应用线程在哪个 CPU，内核就尽量让它处理对应网络包。**

这样可显著减少：

* softirq 在 CPU 间迁移
* 网络锁竞争
* skb 缓存丢失、缓存行抖动

### Redis/Nginx 实测（来自 Facebook / Cloudflare 数值）

* tail latency ↓ 15–40%
* context switch ↓ 20%
* softirq migration ↓ 60%+

特别适合 10/25/40/100G NIC

---

# 3. epoll、io_uring：减少阻塞、减少系统调用

想象线程每次处理请求都要“跑进内核”，系统调用就是一次昂贵的“电梯旅程”：

* 上下文切换（syscall → 内核 → 用户态）
* 缓存刷掉（从用户态切到内核态）
* TLB 失效风险

I/O 多了，抖动就大。

### epoll

老牌方式，事件通知。避免一线程一连接造成的大量阻塞线程。

缺点也很明显：

* 每次 epoll_wait 都要用户态/内核态切换
* 需要反复拷贝 event struct
* 大量 FD 管理成本高

### io_uring

一种“共享 ring buffer”的思路：
提交请求、获取完成，不需要每次 syscall。

**一次 syscall 可以提交/收割一批 IO 请求。**

优势非常直观：

* syscall 次数减少 10x–100x
* 不依赖 epoll/kqueue，减少 FD 管理
* 支持 zero-copy、sendmsg/recvmsg 批量处理

### Java 场景

JDK 21 的 Loom 搭配 io_uring 已经有初步支持（Through Project Panama & incubating APIs）。

像 Netty 也在逐步支持 `netty-incubator-transport-io_uring`。

---

# 4. Huge Pages：降低 TLB miss，提升内存访问效率

TLB（Translation Lookaside Buffer）是 CPU 用来查询虚拟地址 → 物理地址的高速缓存。

普通页是 4KB
HugePage 是 2MB 或 1GB（取决于 CPU）

### 为什么大页能提高性能？

因为 CPU TLB 容量有限：

* 例如一个 TLB 可能只能缓存 256 个 entry
* 256 * 4KB = **只覆盖 1MB 地址空间**
* 256 * 2MB = **覆盖 512MB 地址空间**

这意味着：

**HugePages 可以极大减少 TLB miss，降低重新查页表的成本。**

对于 Java：

* 老年代大到几 GB，TLB miss 会让对象访问延迟暴涨
* 开启大页后 Copy/G1 GC 也更快

### JVM 使用大页

```
-XX:+UseTransparentHugePages
或
-XX:+UseHugeTLBFS -XX:LargePageSizeInBytes=2m
```

大规模系统中（如 ElasticSearch、Kafka、HBase）实测：

* TLB miss 减少 30–85%
* GC pause 缩短 5–25%
* 读写延迟改善 5–15%

---

# 5. 将线程绑定到固定 CPU（Affinity）：提高 cache 命中

这个和 cpuset 类似，但更细粒度。

cpuset 约束“容器里的所有线程只能在一组 CPU 跑”
affinity 约束“这个线程应该跑在哪个 CPU 上”

对于高线程并发场景：

* Netty EventLoop 线程
* Redis 单线程
* Kafka Reactor 线程
* 性能敏感的计算线程

如果线程反复在 CPU 之间迁移，那每次 CPU cache 热度都会丢掉。

线程绑定使得：

* L1/L2 cache 热度保持
* TLB 不会因为 migration 而 flush
* NUMA 访问可控

高频系统（交易撮合、推荐系统、音频实时处理）提升明显。

---

# 总结：这些优化的共同目标

所有优化都在搏斗同一个敌人：

**迁移、抖动和无谓的清缓存**

它们导致：

* L1/L2/L3 miss
* TLB miss
* 系统调用浪费
* NUMA 跨节点访问
* softirq 跳来跳去
* CPU cache line bouncing

最终让 tail latency（P99/P999）变高。

在大型系统里，只要改善其中一条路径，就能看到 5%–30% 的效果；多项结合会形成级联收益。

