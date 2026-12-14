---
layout: post
title: "Taurus for PostgreSQL 冷读优化设计：异步预读与本地 NVMe 二级缓存"
tags: [PostgreSQL, Storage, NVMe]
---

2026-12-14 · 方案评审稿

对一张刚挂载到计算节点的表执行 `SELECT count(*) FROM t`，如果执行计划选择全表扫描，计算节点的内存和本地盘都没有数据，第一遍需要从远端取回全部目标页。**第一遍的收益来自减少远端往返、重叠 I/O 与计算。第二遍能省多少远端流量，取决于第一遍留下了哪些页，以及这些页是否仍然有效。** 两种收益要独立验收。

本文给出面向 Taurus for PostgreSQL 的候选内核设计。文中的模块名、接口、参数和性能门槛均为建议，尚无 Taurus 实测数据。厂商公开资料仅用于说明可借鉴的机制。

## 1. 先确定瓶颈和部署边界

[华为云公开的存储规格](https://support.huaweicloud.com/productdesc-taurusdb-pg/taurusdb_01_0012.html)列出了云硬盘选项。仅凭产品名称无法推断目标版本有按 LSN 读页的服务，也无法确认计算节点有独享 NVMe。开发前要从目标版本的调用栈、设备拓扑和存储协议确认以下分支。

| 实际条件 | 接入方式 | 限制 |
|---|---|---|
| 远端页服务，计算节点能识别物理页及版本 | 在存储管理器适配层合并读、流水提交，接入页失效通知 | 先确认版本语义、分片边界、最大请求和取消协议 |
| 云盘或共享文件系统 | 在文件 I/O 层做连续向量读，沿用文件系统一致性协议 | 先量化 OS page cache 和设备预读，缺少跨节点失效保证时关闭自建 L2 |
| 没有独立本地 SSD | 仅上线批读、预读和资源治理 | 避免把缓存写回同一远端卷 |
| 有本地盘，与临时文件共用 | 预留临时空间并限制缓存带宽和容量 | 临时文件压力升高时先停缓存填充 |

首期覆盖永久表 main fork 的普通顺序扫描，先单机单后端，再扩展到并行扫描。索引、VM、FSM、临时表、非日志表、恢复和备份专用路径默认走原实现。保持 PostgreSQL 的快照、可见性判断、WAL、脏页刷写和错误传播语义。L2 可随时丢失，不能承担唯一持久副本。

### 1.1 一次 count 要测什么

先保存执行计划。若命中 Index Only Scan，主要读的是索引和可见性映射，还可能回表。此时应跟踪 Heap Fetches，单独建立索引读实验。只有确认是 Seq Scan 或 Parallel Seq Scan 才按本文的堆扫描模型分析。

| 状态 | 计算节点 L1 | 本地 L2 | 主要观察 |
|---|---|---|---|
| 首次冷扫 | 冷 | 冷或关闭 | 远端请求大小、在途字节、首批延迟、稳定吞吐 |
| 重复扫描 | 冷 | 热 | 本地有效命中、远端读字节下降量、SSD 读带宽 |
| 内存基线 | 热 | 任意 | 元组可见性、聚合和 CPU 上限，使用装得下的子集 |
| 混合压力 | 在线热点 | 部分热 | 扫描挤出的在线页、点查尾延迟、写放大 |

L1 冷只描述 shared_buffers。OS、代理以及远端服务本身可能仍热。记录每层的清理方式和实际计数，无法控制的层标为未知。计划中的 shared read 不能直接换算成远端 RPC 数。

## 2. 云产品和开源实现如何影响选型

| 产品或项目 | 可核对的机制 | 本方案采用的部分 |
|---|---|---|
| [Neon 顺序预读](https://neon.com/blog/recent-storage-performance-improvements-at-neon)、[Lakebase 计算缓存](https://neon.com/blog/improving-lakebase-compute-cache-part-1) | 扫描提前发页请求，计算节点保留本地文件缓存，大规格节点可用 NVMe | 管线并发和本地缓存分别开关，按页核验预读结果 |
| [Aurora PostgreSQL Optimized Reads](https://aws.amazon.com/blogs/database/new-amazon-aurora-optimized-reads-for-aurora-postgresql-with-up-to-8x-query-latency-improvement-for-i-o-intensive-applications/) | 周期性寻找可能被淘汰的缓冲页，提前写 NVMe，修改时失效，读副本也处理变更 | 后台候选页写入放在二期，前台淘汰不等 SSD |
| [Azure HorizonDB](https://techcommunity.microsoft.com/blog/adforpostgresql/rethinking-memory-management-for-azure-horizondb-on-disaggregated-storage/4562638) | 扩大内存缓存，结合 SSD 和向前异步读，调整了原生 ring 的使用方式 | 对照测试受限 ring 与禁用 ring 对混合负载的影响 |
| [阿里云 PolarDB PostgreSQL](https://www.alibabacloud.com/help/en/polardb/polardb-for-postgresql/read-ahead-and-pre-extension) | 文档描述了特定版本的 128 KiB 预读和缓冲区拷贝 | 以 128 KiB 为实验起点，同时测拷贝 CPU 与内存流量 |
| [Google AlloyDB](https://docs.cloud.google.com/alloydb/docs/index-prefetch-overview) | 按索引访问模式设计预读 | 执行计划分流，避免把顺扫窗口套到随机索引访问 |
| [RDS PostgreSQL](https://aws.amazon.com/blogs/database/understand-memory-management-in-amazon-rds-for-postgresql-to-avoid-out-of-memory/) | shared_buffers 与操作系统文件缓存共同消耗内存 | 云盘路径保留 page cache 对照组，记录重复驻留 |

### 2.1 两个容易误读的 AWS 数字

AWS 的最高 5 倍实例内存缓存容量和最高 8 倍查询延迟改善，适用于符合条件的实例和负载。原先要访问 Aurora 存储的页在后续请求中由 NVMe 服务，才有这类收益。不能用 8 倍作为空盘首扫目标。

按 [AWS 配置说明](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.optimized.reads.html)，分层缓存要求适配的本地盘实例和 I/O-Optimized 配置。启用后 shared_buffers 会缩减约 4.5% 给缓存元数据，NVMe 还要为临时对象和内部用途留下空间。比较时同时看 aurora_orcache_hit 与 aurora_storage_read。普通 RDS PG 的临时对象加速不能等同于永久数据页分层缓存。公开材料不足以复原 Aurora 的打分公式、哈希表布局或 ring 参数。

### 2.2 代码借鉴边界

本次对照中，可直接核对 PostgreSQL 计算节点 L2 完整读写路径的是 Neon。其余厂商的公开产品文档不足以确认有对应开源实现。

* [Neon PG16 heapam.c](https://github.com/neondatabase/postgres/blob/REL_16_STABLE_neon/src/backend/access/heap/heapam.c) 展示顺扫窗口推进。[pagestore_smgr.c](https://github.com/neondatabase/neon/blob/main/pgxn/neon/pagestore_smgr.c) 中可沿 neon_prefetch 和 neon_readv 跟踪已提交请求、本地命中和缺页回源。
* [file_cache.c](https://github.com/neondatabase/neon/blob/main/pgxn/neon/file_cache.c) 展示分块目录、页状态、LRU 和预读回填时的版本检查。其文件缓存可使用普通文件 I/O，不能据此推断所有部署都绕过 OS 缓存。[communicator.c](https://github.com/neondatabase/neon/blob/main/pgxn/neon/communicator.c) 的在途请求队列与 PG 缓冲区替换 ring 分工不同。
* [CacheLib HybridCache](https://cachelib.org/docs/Cache_Library_Architecture_Guide/hybrid_cache/) 是通用 DRAM 与 SSD 缓存库，[Navy](https://cachelib.org/docs/Cache_Library_Architecture_Guide/navy_overview/) 提供设备布局、准入和回收思路。PG 已有多进程共享内存、页身份和恢复协议，首版自行维护固定页槽，避免另建通用对象生命周期。
* [MiniMax MFlashKV](https://github.com/MiniMax-AI/MFlashKV) 的公开 I/O 引擎面向加速器与 SSD 数据搬运。[论文](https://arxiv.org/html/2612.09588v1#S7)中的分层预取和有界中转缓冲值得借鉴。PG 初版用 CPU 驱动异步读写，省去 GPU、RDMA 和用户态 NVMe 驱动依赖。

## 3. 架构与模块职责

```text
扫描器 → PG Buffer Manager ── L1 命中 → 执行器检查可见性并聚合
                │
                └─ 缺页且取得 I/O 所有权 → 读调度器
                                           ├─ L2 有效 → NVMe 读 ─┐
                                           └─ 其余页 → 远端批读 ─┤
                                                                 ↓
修改 / 回放 / DDL / 角色变化 → 失效与代次推进 → 身份、版本和数据校验
                                                   ├─ 有效 → PG Buffer
                                                   └─ 可复用的远端页
                                                        ↓
                                               有界写队列 → NVMe
                                                        ↓
                                               复核代次并发布目录
```

| 模块 | 持有状态 | 生命周期 |
|---|---|---|
| ScanReadStream | 下一消费块、下一调度块、窗口、取消代次 | 一次扫描，rescan 更换代次 |
| ReadScheduler | 实例、租户和查询的字节额度，请求队列 | 节点共享，按需求读与推测读分级 |
| StorageAdapter | 请求标识、分片映射、版本凭证、超时 | 单次物理 I/O |
| LocalPageCache | 分区目录、物理槽、有效位和引用 | 计算节点本次启动 |
| CacheWriter | 不可变页副本、写入令牌和完成队列 | 有界共享队列与后台工作进程 |
| InvalidationManager | 节点 epoch、关系代次、页失效序列 | 与回放和角色切换同步 |

PG 18 可先沿 [read_stream.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/aio/read_stream.c)、[bufmgr.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/buffer/bufmgr.c) 和 [freelist.c](https://github.com/postgres/postgres/blob/REL_18_STABLE/src/backend/storage/buffer/freelist.c) 检查 ReadStream、StartReadBuffers、WaitReadBuffers 和批量读策略。目标分支若没有相应异步接口，先在适配层使用有界共享中转池，消费时仍走原 Buffer Manager 的安装与并发仲裁。禁止后台进程保存其他后端的私有指针。

## 4. 首次冷扫的请求路径

### 4.1 生成与合并

1. 扫描器按实际块分配结果提供未来范围，遵守扫描起点、同步扫描回绕、并行 worker 分配和关系末尾。不能简单地在每个 worker 当前块后再取相同的一段。
2. 探测 L1。对已有 I/O 的页复用原请求。需求读取加入等待，推测读取跳过。保留 PG 原有 I/O 所有权和 pin 规则。
3. 对缺页批量探测 L2，在锁内取得槽引用和版本快照，释放锁后提交 I/O。缓存探测失败直接进入远端集合。
4. 按物理连续性、关系、fork、segment、分片、版本兼容性和协议上限拆分远端请求。初始上限为 16 个 8 KiB 页。支持离散向量的协议可以一次提交多个区间，按页记录完成。
5. 完成顺序可以乱序，消费按扫描器要求推进。每页通过原生校验与一致性检查后才能标为有效。推测请求错误留到实际消费时通过原路径确认，未消费的页不应让提前结束的查询失败。

例如块 0–15 中，0–3 已驻留 L1，6–7 命中 L2，12 正在由其他后端加载。只发出 4–5、8–11、13–15 三段远端读，共 72 KiB。若对端只支持单页 RPC，采用多请求流水线并记录真实 RPC 数，不能把客户端批次当作物理合并收益。

### 4.2 窗口如何计算

单个串行 8 KiB 读耗时 0.5 ms 时，理论吞吐约 15.6 MiB/s。以目标带宽 2 GiB/s、负载下单批平均完成时间 0.5 ms 估算，需要约 1.024 MiB 在途数据。每批 128 KiB 时向上取整为 9 批。该计算用于确定压测起点，实际最优值受排队、分片热点和消费者速度影响。

```text
bytes_needed = target_bytes_per_second * mean_completion_seconds
batch_count  = ceil(bytes_needed / mean_useful_batch_bytes)
window_bytes = min(scan_cap, query_remaining, tenant_remaining,
                   instance_remaining, pin_budget_bytes, transport_capacity)
```

初始 2 批，每消费 64 批评估一次。消费等待明显、预读利用率超过 90% 且需求队列正常时增加一批。取消浪费超过 20%、需求读排队超预算或 OLTP 延迟越界时减半。首版单扫描上限 32 批即 4 MiB，额度不足时降至按需读。并行 worker 共享查询上限。实例预留独立需求读额度，推测读永远不能耗尽最后一份前进资源。

### 4.3 取消和故障

请求记录包含请求 ID、扫描代次、块范围、完成位图、资源所有者和截止时间。LIMIT、rescan、语句取消或进程退出时停止新提交，撤销未发队列。已提交请求由完成端负责最终释放资源。设备确认停止访问内存之前，不能释放或复用目标缓冲区。多个消费者共享的需求读继续执行。通过一次性终态转换保证额度只归还一次。

本地短读、校验失败和设备错误均使槽失效，并通过原远端路径读取。远端部分成功时仅重试缺页，遵守语句超时和原有错误策略。真实存储损坏按 PG 原语义报告。禁止用旧缓存掩盖错误。

## 5. NVMe 二级缓存

### 5.1 准入策略决定第二遍能否加速

| 场景 | 首版策略 | 理由 |
|---|---|---|
| 已标记会重复扫描，工作集能装下 | 首遍取回后异步填充，受写额度约束 | 第二遍即可命中 |
| 访问模式未知 | 记录有界的区间访问历史，第二次独立扫描再准入 | 最早第三遍受益，单次扫描不写满盘 |
| 已知一次性或远超容量 | 绕过填充，保留已有有效命中 | 避免循环扫描淘汰整个工作集 |
| 高频随机页 | 二期按访问频率和淘汰候选写入 | 避免重复写入热页 |
| 写压力、临时空间或内存紧张 | 丢弃待填充项，保留正常读 | 保障前台进度 |

访问历史按关系代次、区间和扫描 ID 去重，同一次并行扫描的多个 worker 仅计一次。对明确重复的任务提供会话级提示，受实例策略和配额约束。首版不解析 SQL 文本猜测重复性。若远端读速率超过 SSD 可持续写带宽，填充覆盖率会降低，必须报告被丢弃的字节。

### 5.2 目录和设备布局

逻辑身份由存储命名空间、节点角色 epoch、表空间、数据库、物理关系标识、关系代次、fork 和块号组成。按 1 MiB 即 128 个标准页分组，哈希键使用组号，组内用块偏移定位。实际实现按 BLCKSZ 计算。

```text
ChunkEntry {
    key, slot_id, slot_generation, refs, clock_ref
    valid_bitmap, filling_bitmap, invalidating_bitmap
}
PageMeta {
    coherence_token, checksum
}
FillTicket {
    key, page_offset, epoch, relation_generation, invalidation_seq,
    slot_id, slot_generation, immutable_payload_ref
}
offset = slot_id * chunk_bytes + page_offset * BLCKSZ
```

目录分区加锁，锁内只做查找、状态转换与引用计数。写队列传递共享池偏移。预分配缓存文件，首版采用对齐的固定偏移读写，评估 buffered I/O 与 Direct I/O 两组。Direct I/O 需要验证设备和文件系统对齐要求。可用 io_uring 时单独评估提交开销与完成处理。跨进程共享裸文件描述符须经初始化协议管理。

按 chunk 使用近似 CLOCK 回收。优先选择无引用、无在途 I/O 的冷槽，找不到候选则跳过填充。随机页可能只使用一组中的 1/128，持续监测有效页字节与分配字节之比。低利用率时缩小分组或单独引入稀疏页区。

### 5.3 发布和失效协议

正确性依赖两个独立条件。目录代次防止物理槽复用，存储一致性凭证保证页可用于当前读。PostgreSQL 的 MVCC 快照仍由执行器解释。单独比较 PageLSN 与查询快照无法证明页面可用。

```text
ABSENT -> FILLING -> VALID -> INVALIDATING -> ABSENT
              |                    ^
              +--------------------+
```

* 发远端请求前，在与失效事件同步的保护下注册待回填记录并捕获代次。首次登记前已经发生的变化由权威读协议处理。没有有效凭证或无法追踪变更时跳过缓存。
* 远端返回后从已校验的稳定镜像复制到有界写池。不得排队保存可变 Buffer 内容的裸指针。队列满立即放弃填充。单页同时只允许一个写入者。
* 写完成后重新加锁，核对键、节点 epoch、关系代次、页失效序列、槽代次和写票据。全部匹配才发布 VALID。失败则回收，不能重新置位。
* 本地读在锁内取得引用，解锁读盘，完成后复核凭证和校验值。最后一次验证与 PG Buffer 发布必须和修改、回放共用同步协议，防止检查后到安装前发生失效。无法建立这个顺序时关闭对应路径。
* 失效立即清除可见位并推进序列。已提交写即使失去发布资格，也必须等待设备完成才能复用槽。仅在回调中检查代次无法阻止旧 DMA 覆盖新数据。

| 变更来源 | 必须建立的顺序 |
|---|---|
| 主库修改页 | 在修改可被其他读取者观察前失效，包含非普通 DML 的页面改写；脏页仍受原缓冲区和刷写规则保护 |
| 只读节点 WAL 回放 | 在推进对外可读水位前处理对应失效；通知缺口时禁用 L2 并换代 |
| TRUNCATE、DROP、重写、物理标识复用 | 在重新开放访问前推进关系代次，首版整关系失效 |
| 重启、切主、时间线切换、存储重挂 | 停止新命中，隔离并排空旧 I/O，重建空目录后重新开启 |

例子：读请求捕获序列 41，随后回放修改该页并推进到 42。旧页 SSD 写完成时，即使校验和正确也必须放弃发布。若该页原先已有本地读在途，读完成后同样重新校验，失败则重新经过 PG 缓冲区仲裁。该竞态需要用可控暂停点覆盖。

## 6. 内存、ring 与 OOM 防护

PG 的批量读 ring 复用 shared_buffers 中的一组槽。增大 ring 会改变可同时保留的扫描页和对在线热点的挤压，不会额外分配等量的 shared_buffers。真正需要单独计费的包括中转内存、缓存目录、不可变写副本、并行执行器和内核内存。pin 过多还可能使可替换槽不足，即使系统剩余内存充足也会阻塞。

以 128 GiB 内存、1 TiB **可用于缓存**的 NVMe 为算例。以下是容量规划起点，部署时按容器实际限制重新计算。

| 用途 | GiB | 执行方式 |
|---|---:|---|
| shared_buffers | 80 | 固定，含扫描 ring 使用的页 |
| L2 目录和版本信息 | 2 | 启动时核算结构体真实尺寸，超限缩小缓存 |
| 额外预读中转 | 2 | 全实例共享；可直接读入受保护的 PG 缓冲区时缩减 |
| 异步填充池 | 1 | 固定大小，满则丢弃 |
| 后端及执行器预算 | 27 | 连接池、并行度、排序和哈希节点联合约束 |
| 操作系统及其余开销 | 16 | 包括内核、文件缓存、其他共享内存及安全余量 |

1 TiB / 1 MiB = 1,048,576 个组。假设每组目录 128 B，仅组目录就占 128 MiB。全盘有 134,217,728 个标准页，每页 12 B 的版本和校验信息占 1.5 GiB。若对齐后变为 16 B，仅页元数据就占满 2 GiB。必须以实际 sizeof、哈希负载因子、空闲表和锁开销反推允许的槽数，不能只按磁盘容量配置。实例预算也不能直接折算成单个 work_mem，多个执行节点可同时分配。

窗口上限取存储可接受并发、可用 pin、ring 可复用槽和内存额度的最小值。若采用中转池，尚未安装的预读页计入中转额度；若直接读入共享缓冲区，则计入 pin 预算。避免重复计费。压力升高时先停填充，再缩小推测读窗口，最后限制并行扫描并发。需求读保留独立额度。

## 7. 开关、观测与降级

以下名称均为拟议接口。默认关闭新路径，允许按节点和会话灰度。会话只能在节点上限内调小资源或修改准入提示。

| 配置 | 试验值 | 作用 |
|---|---|---|
| taurus.scan_read_mode | legacy / batch / async | 分离合并与流水线收益 |
| taurus.scan_batch_kb | 128 | 合并上限，按协议和 BLCKSZ 裁剪 |
| taurus.scan_window_kb | 4096 | 单扫描在途上限 |
| taurus.lfc_mode | off / lookup / populate | 关闭、只查、允许填充；只查时仍执行失效 |
| taurus.lfc_admission | auto / repeat / bypass | 未知模式、明确复用、跳过填充 |
| taurus.lfc_write_mbps | 按设备混跑标定 | 令牌桶限制缓存写入，另设每日写入预算 |

统计按节点、租户、读类型和时间窗口聚合，避免用页号作为监控标签。记录需求与推测读各自的排队时间、服务时间和端到端延迟。关键指标采用下列口径。

```text
预读利用率 = 最终由扫描消费的预读页 / 已完成的预读页
L2 有效命中率 = 验证后成功交付的本地页 / 进入 L2 查询的需求页
回源削减率 = 1 - 试验组远端读取字节 / 同计划同数据基线远端读取字节
填充覆盖率 = 扫描结束并排空队列后仍有效的目标页 / 目标工作集页
槽利用率 = 有效页字节 / 已分配槽字节
主机写入比 = 缓存设备实际写入字节 / 新准入的逻辑页字节
```

分母为零时报告无样本。预读利用率按已结束扫描结算。回源统计包含取消、重试和未消费预读，避免隐藏额外流量。独立记录队列丢弃、版本拒绝、校验失败、重复 I/O、pin 等待、最老在途请求年龄、SSD 写入寿命与临时空间余量。

本地盘错误率或延迟连续越界时停止新查找和填充，仍处理旧请求的完成与释放。若失效事件可能缺失，切换 epoch 并丢弃整个目录。恢复时先小流量探测，再重开填充。远端过载时优先削减预读，防止本地故障同时引起回源风暴。

## 8. 可复现实验与验收

### 8.1 建表与计划固定

在隔离测试实例执行。示例先生成约千万行，按实际关系大小调整行数。固定行宽、数据分布、PG 版本、统计信息、实例规格和并发度。准备数据后另行建立目标缓存状态，建表和 VACUUM 本身会加热缓存。

```sql
CREATE TABLE scan_probe AS
SELECT i AS id, repeat(md5(i::text), 6) AS payload
FROM generate_series(1, 10000000) AS g(i);

VACUUM (FREEZE, ANALYZE) scan_probe;
SELECT pg_size_pretty(pg_relation_size('scan_probe'));

BEGIN;
SET LOCAL max_parallel_workers_per_gather = 0;
SET LOCAL enable_indexscan = off;
SET LOCAL enable_indexonlyscan = off;
SET LOCAL enable_bitmapscan = off;
SET LOCAL jit = off;
EXPLAIN (ANALYZE, BUFFERS, SETTINGS, TIMING OFF, SUMMARY ON)
SELECT count(*) FROM scan_probe;
ROLLBACK;
```

另跑原始 SQL 记录真实结果和客户端耗时。第二组恢复默认优化器和并行参数，记录实际启动的 worker 数。使用小于 L1、介于 L1 与 L2、超过 L2 三档关系。测试真正的首次读取用独立新计算节点或可验证的测试清理接口。测 L2 热时保留本地目录，通过受控替换 L1 并验证计数建立状态。首版重启会丢失 L2，不能用重启构造该组。禁止在共享生产主机清空系统缓存。

### 8.2 消融矩阵

| 组别 | 变化 | 要回答的问题 |
|---|---|---|
| A | 本地 PG，独立测冷盘与 OS 热缓存 | 本地对照差距来自哪里 |
| B | Taurus 原路径 | 远端请求粒度、排队和执行器各占多少 |
| C | B + 同步合并 | 减少请求数本身的收益 |
| D | C + 异步窗口，L2 关闭 | 首次冷扫能否逼近远端吞吐上限 |
| E | D + 首遍异步填充 | 写 SSD 对首遍的成本与实际覆盖率 |
| F | E 后立即重扫，再测写队列排空后重扫 | 用户实际等待与理想热缓存收益的差距 |
| G | D/E/F 分别叠加点查与更新 | ring、内存和 SSD 竞争对在线业务的影响 |

先分别测同一协议、同一分片分布和相同限速下的远端纯读带宽，以及内存热扫 CPU 上限。每组至少做 5 次独立重复，报告中位数、范围和原始样本。OLTP p99 由足量事务计算，不能用五次扫描推断。固定数据量后比较 32/64/128/256 KiB 批量、1/2/4/8/16/32 批窗口和 1/4/8 worker。每轮只改一个变量，达到稳定吞吐后选择更小窗口。

建议评审门槛如下，均待基线测量后确认。

* I/O 受限的长顺扫，D 组稳定吞吐达到同条件远端可用带宽的 80%，完整顺扫预读利用率至少 95%。另报首批等待和端到端总时长。
* 工作集可容纳、显式首遍准入、无并发更新并完成填充时，F 相比 D 的远端读字节减少至少 90%。同时报告首次加第二次的合计耗时。
* G 在相同在线吞吐下点查 p99 回退不超过 10%，无 OOM、长期 pin 泄漏或需求读饥饿。
* 任何陈旧页、错误结果或失效遗漏均阻止发布。计数相同仍可能读到旧值，必须校验内容。

### 8.3 正确性与故障注入

| 暂停点或故障 | 并发动作 | 通过条件 |
|---|---|---|
| 远端提交后、缓存写完成前 | UPDATE 或 WAL 回放 | 旧票据无法发布，新快照读取新值 |
| 本地读完成后、安装前 | TRUNCATE、重建、关系标识复用 | 旧页无法进入新关系 |
| 异步写已提交 | 取消、槽回收、设备延迟完成 | 引用排空前不复用，额度最终归零 |
| 读取缓存文件 | 短读、位翻转、ENOSPC、设备掉线 | 本地失效并按原语义回源，写失败不阻塞提交 |
| 推进副本水位前 | 丢失失效事件、提升主库 | 旧 epoch 不可见，重新建立一致性后才启用 |
| 多会话争同页 | 读者退出、worker 崩溃、超时 | 无永久等待、重复释放或悬挂 I/O |

静态数据比较行数、主键和内容摘要。并发测试使用控制事务与明确提交屏障，对相同可见性条件下的新旧快照分别核验。增加只改 payload、不改变行数的用例。对切主和副本回放以可读水位为准，区分正常复制延迟和缓存陈旧。

## 9. 实施顺序与回滚

| 阶段 | 最小交付 | 进入下一阶段的条件 |
|---|---|---|
| P0 | 原路径追踪、存储协议与失效能力清单、A/B 基线 | 明确瓶颈和真实设备拓扑 |
| P1 | 连续缺页合并、部分失败处理 | C 组减少物理请求，校验无差异 |
| P2 | 有界异步窗口、取消、并行额度与在线保护 | D/G 验收通过，可独立发布 |
| P3 | 单节点只读或不可变数据 L2、写队列、目录和故障旁路 | 证明有效期，完成 E/F 测试 |
| P4 | 主库修改、读副本回放、DDL 和角色切换失效 | 所有竞态与故障测试通过后开放可变数据 |
| P5 | 淘汰候选预写、稀疏布局、热点预热 | 依据复用距离和 SSD 写成本逐项决策 |

回滚时关闭填充和新命中，推进节点代次，取消未提交的预读，排空设备请求，切回原读路径。目录和文件最后回收。保留原始指标便于复盘。各阶段均不改变持久数据格式。

若 D 组已经持续跑满远端限额，继续扩大窗口只会增加排队。此时针对首遍扫描应评估减少读取字节、列式副本或带可见性语义的聚合下推。若 D 组远低于带宽上限且 CPU 已满，先检查页拷贝、校验、解压与元组处理。只有观察到可复用工作集时，才值得为 L2 长期支付内存、设备和一致性成本。
