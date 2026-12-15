---
layout: post
title: "Taurus MySQL 的半秒慢 SQL 突刺：binlog 轮转时，谁持有 LOCK_log？"
tags: [MySQL, InnoDB, Binlog, Performance]
---

2026-12-15 · 故障分析，根因待验证

一批只更新一行的 SQL，偶尔却有两三百条一起跑到半秒，随后在几十毫秒内集中结束。把 `max_binlog_size` 从 64 MiB 调到 512 MiB 后，每天出现突刺的秒数从 43 降到 4～6。仍有一个问题解释不了：**一次轮转中，旧文件关闭耗时 696 μs，新文件打开耗时 737 μs，剩下的近半秒去哪了？**

这起案例来自基于 MySQL 8.0.22 的存算分离实例，binlog 和 redo 通过虚拟文件写入远端存储。实例开启 GTID，`sync_binlog=1`，`innodb_flush_log_at_trx_commit=1`，`binlog_order_commits=OFF`。下面的现场数据来自两次突刺的日志摘录。代码链接指向上游 8.0.22，涉及 Taurus 改动的地方还需要用对应版本的代码或运行时数据验证。

## 1. 两次突刺里，最有用的是结束时间

把每次突刺所在秒的起点记为 0，所有时间均为毫秒。

| 观察项 | 事件 A | 事件 B |
|---|---:|---:|
| 慢 SQL 条数 | 221 | 282 |
| Query_time 中位数 | 515 | 521 |
| SQL 开始区间 | 204～236 | 159～203 |
| SQL 结束区间 | 715～737 | 676～720 |
| 所有慢 SQL 执行区间的交集 | 479 | 473 |
| PerfCounterInfo 请求区间 | 31～1403 | 30～744 |

两次都有旧 binlog 在同一秒更新，前后文件间隔约 37 秒，文件大小接近 512 MiB，符合自然写满轮转的特征。两个文件序号相差 81，时间相差 3000 秒，平均每 37.0 秒轮转一次。**多数轮转都很快。** 按这个速率估算，一天约有 2300 次轮转，只有几次能在慢日志里看到这样的突刺。

大量不同的单行 UPDATE、INSERT 几乎同时完成，适合沿共享等待点排查。不过，479 ms 来自最早结束时间 715 减去最晚开始时间 236。这个差值只能说明这批语句同时在执行，无法给出某把锁的持有时长。

这里还有一个选择偏差。慢日志阈值恰好是 500 ms。假设提交停顿持续 520 ms，忽略其他执行时间，停顿开始 10 ms 后到达的事务要等 510 ms，会进入慢日志。50 ms 后到达的事务同样受影响，却只等 470 ms，慢日志里看不到它。这样一来，样本的开始时间天然集中在停顿的前几十毫秒。

因此，不能从 221 条慢 SQL 推算提交组大小，也不能凭两次交集都接近半秒就去找写死的 500 ms 超时。测试环境可以降低阈值，观察越晚到达的事务是否等待越短、结束时间却仍然集中。

## 2. 一笔普通事务如何拖住下一批提交

先看上游 [ordered_commit() 的轮转入口](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L8945-L8987)。leader 唤醒同组线程、完成自己的 finish_commit()，随后重新获取 LOCK_log，执行 rotate()。自动清理发生在释放 LOCK_log 之后。

这里有两个容易混淆的时间段。轮转线程**等着拿锁**时，需要找到当时的持有者。轮转线程**已经拿到锁**时，才需要拆解轮转内部的耗时。

### 没有显式 XA，也可能有 prepared XID

在上游，普通 InnoDB 事务也可能走 binlog 与存储引擎之间的内部两阶段提交。

1. [提交时构造 Xid_log_event](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L8087-L8103)。满足内部 2PC 条件的普通事务也走这条路径。
2. [flush 成功写入 XID 后增加计数](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L8214-L8226)。
3. 关闭提交排序时，各线程自行完成 [finish_commit()](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L8579-L8617)。在这个版本的常规路径中，ha_commit_low() 返回后才递减计数，随后再处理尚未更新的 GTID。
4. [new_file_impl()](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L6430-L6447) 在拿 LOCK_index 之前等待计数清零。

```cpp
mysql_mutex_lock(&LOCK_xids);
while (get_prep_xids() > 0) {
  mysql_cond_wait(&m_prep_xids_cond, &LOCK_xids);
}
mysql_mutex_unlock(&LOCK_xids);
mysql_mutex_lock(&LOCK_index);
```

条件等待会暂时释放 LOCK_xids，轮转线程仍然持有 LOCK_log。只要上一批有一个已经写入 XID 的事务迟迟没有完成引擎提交，就可能出现下面的等待关系。

```text
上一批 follower     ha_commit_low() ────────────────── dec_prep_xids()
轮转线程             持有 LOCK_log，等待 XID 归零 ─────── 继续轮转并解锁
下一批 flush leader        等待 LOCK_log ───────────────────── 开始 flush
下一批 followers           等待 COND_done ───────────────────────── 被唤醒
```

[组提交的入队代码](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/rpl_commit_stage_manager.cc#L257-L296)解释了为什么可能只看到一个线程长时间等待 LOCK_log，而大量线程都在等 COND_done。后者能反映影响范围，定位原因要继续追 leader。

现场开启了 `rds_xa_crash_safe`。需要核对这个开关对普通内部 2PC 的计数和轮转等待分别做了什么。仅凭业务没有显式 XA，还无法排除这条链。如果真的捕获到 prep_xids_cond 长等待，下一步还要找到最后一个未递减计数的事务。

## 3. 为什么文件操作很快，仍然值得查全量监控采集

事件 A 的窗口里，虚拟文件 append 平均 22 μs，sync 平均 414 μs，redo 等待刷新平均约 1.3 ms。旧文件关闭和新文件打开各观测到一次，两者合计约 1.43 ms。事件 B 则遇到了计数器重置边界，窗口里看不到 close 计数。

这些数据缩小了范围。平均值无法给出单次调用的上界，计时器之外的等待也不会出现在这些数字里。尤其值得补查三处。

| 位置 | 可能遗漏的时间 | 验证办法 |
|---|---|---|
| 文件关闭 | 计时开始之前的 finalize、对象析构 | 在外层调用前后单独计时 |
| 文件名生成 | 上游 [find_uniq_filename()](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L3572-L3605) 会遍历目录 | 检查虚拟文件版本是否查询元数据或等待文件管理锁 |
| 索引更新 | 上游 [add_log_to_index()](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/binlog.cc#L5204-L5244) 涉及复制、同步与替换 | 计量整个索引更新过程，区分拿锁和持锁执行 |

还有一个巧合。两次 PerfCounterInfo 请求都在该秒约 30 ms 时启动，慢 SQL 分别在请求开始后约 684 ms 和 646 ms 开始集中结束。监控每 30 秒采集一次，两次突刺都落在相同的采集相位。

现场分析显示，全量 dump 持有 catalog 互斥锁，遍历约 31 万个计数器。已有计数器的热路径更新使用原子操作。**但轮转还会创建和销毁文件对象。** 如果对象构造、析构、计数器注册、注销或动态查找也需要同一把锁，就可能只有轮转与 dump 重叠时才出现长等待。这条调用链目前还没有得到证明。

验证时要分别记录 catalog 锁的等待时间、持有时间和 Agent 请求总时间。事件 A 的请求持续 1.37 秒，里面还包括传输和解析，不能直接当作持锁时间。

一个成本较低的对照实验是在测试环境固定写入速率和文件大小，把采集相位平移 7 秒。记录**所有轮转**的起止时间，分别统计与 dump 持锁区间重叠和不重叠时，每千次轮转出现多少次长停顿。再做一组暂停全量 dump 的对照。只看两次出问题的样本，缺少正常重叠次数这个分母。

## 4. 下次突刺，先找到 LOCK_log 的持有者

先检查 Performance Schema 的采集条件。以下查询均为只读，事件名以目标版本实际返回为准。

```sql
SELECT NAME, ENABLED, TIMED
FROM performance_schema.setup_instruments
WHERE NAME LIKE '%/MYSQL_BIN_LOG::%';

SELECT NAME, ENABLED
FROM performance_schema.setup_consumers
WHERE NAME IN ('global_instrumentation',
               'thread_instrumentation', 'events_waits_current');
```

注意两个条件变量 `prep_xids_cond` 和 `COND_done`。如果只打开 mutex，很容易漏掉真正的等待。未启用、未计时或缺少对应实例，都会影响结果。

在目标窗口前后各取一次快照。

```sql
SELECT UTC_TIMESTAMP(6) AS sample_utc, EVENT_NAME, COUNT_STAR,
       SUM_TIMER_WAIT / 1e9 AS sum_ms,
       MAX_TIMER_WAIT / 1e9 AS max_ms
FROM performance_schema.events_waits_summary_global_by_event_name
WHERE EVENT_NAME LIKE '%/MYSQL_BIN_LOG::%'
   OR EVENT_NAME LIKE '%LOCK_reset_gtid_table%'
   OR EVENT_NAME LIKE '%LOCK_compress_gtid_table%'
ORDER BY EVENT_NAME;
```

PFS 计时单位为皮秒，换算成毫秒要除以 10⁹。对同一实例的 COUNT_STAR 和 SUM_TIMER_WAIT 做差，遇到重启或清表就丢弃该窗口。MAX_TIMER_WAIT 是累计最大值，前后相减得不到窗口最大值。并发线程的等待时间会叠加，累计值可能远大于墙钟时间。

更有价值的是在停顿尚未结束时，短时重复采样下面这条查询。先在测试环境评估查询开销。

```sql
SELECT UTC_TIMESTAMP(6) AS sample_utc,
       m.NAME, m.LOCKED_BY_THREAD_ID AS owner_thread,
       t.THREAD_OS_ID AS owner_tid, t.PROCESSLIST_ID AS owner_conn,
       w.EVENT_NAME AS owner_wait, w.SOURCE,
       w.TIMER_WAIT / 1e9 AS elapsed_ms
FROM performance_schema.mutex_instances AS m
LEFT JOIN performance_schema.threads AS t
  ON t.THREAD_ID = m.LOCKED_BY_THREAD_ID
LEFT JOIN performance_schema.events_waits_current AS w
  ON w.THREAD_ID = t.THREAD_ID AND w.END_EVENT_ID IS NULL
WHERE m.NAME IN ('wait/synch/mutex/sql/MYSQL_BIN_LOG::LOCK_log',
                 'wait/synch/mutex/sql/MYSQL_BIN_LOG::LOCK_index',
                 'wait/synch/mutex/sql/MYSQL_BIN_LOG::LOCK_sync');
```

拿到 owner_tid 后，按持有者的状态选择下一步。

| 现场观察 | 下一步 |
|---|---|
| LOCK_log 持有者等待 prep_xids_cond | 找到仍未提交完成的事务，检查引擎提交栈和调度时间 |
| 持有者等待 LOCK_index | 对照 LOCK_index 的持有者线程和调用栈，确认是否为 purge |
| 持有者处于 GTID 持久化路径 | 分开测量 SID 锁、开表、MDL、写行和提交 |
| 大量 COND_done 等待，持有者没有可见等待 | 同时观察持有者的运行栈、切出栈和调度时间，排查未插桩的互斥锁 |
| 持有者是正常 flush 线程 | 检查 flush 本身和阶段切换，重新确认轮转线程何时拿到锁 |

两点容易误判。其一，purge 没有删除文件，仍可能持锁扫描。其二，上游 [GTID 持久化代码](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/rpl_gtid_persist.cc#L378-L416) 的 save 路径和 [压缩路径](https://github.com/mysql/mysql-server/blob/mysql-8.0.22/sql/rpl_gtid_persist.cc#L499-L527) 使用的锁不同。仅凭 LOCK_reset_gtid_table 等待增加，无法断定 save 被压缩阻塞。表里只有几行，也约束不了拿锁之前要等多久。

## 5. 如果能改内核，给每次慢轮转留一条记录

在轮转入口用单调时钟记录时间点，先分开测量重新获取 LOCK_log 的等待时间和真正持锁的时间，再拆解持锁区间。

```text
尝试获取 LOCK_log → 获取成功 → 进入 new_file_impl
→ 等待 prepared XID 结束 → 拿到 LOCK_index
→ ha_flush_logs → save_gtids → generate_new_name
→ Rotate_event 写入与 flush → finalize → close
→ open → 索引更新 → 轮转返回 → 释放 LOCK_log
```

记录线程 ID、文件序号、等待前的 prepared XID 数量、各段耗时和未覆盖时间。若 open 内部包含索引更新，按父子区间记账，避免重复相加。可以先把 20 ms 作为诊断日志阈值，释放 LOCK_log 后再输出。为了验证全量 dump 的影响，这组计时应独立于被调查的计数器系统。

现阶段，扩大 binlog 文件已经有效降低了突刺频率。它同时改变了轮转次数和保留期内的文件数量，单凭改善幅度还不能区分这两种影响。下一次最有价值的证据，是**同一次停顿中，LOCK_log 由谁持有、持有了多久，以及持有者在等谁**。这三项能把调查从秒级时间相关推进到具体调用链。
