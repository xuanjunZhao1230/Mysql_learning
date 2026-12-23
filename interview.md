面试题汇总
1.索引失效场景及原因

![MySQL 笔记截图](assets/file-20261221092859668.png)

2.为什么使用B+Tree
高度低；磁盘I/O次数相对较少；数据集中在叶子结点，因此查询路径长度更稳定；链表连接，索引键有序，更适合范围查询、排序和顺序遍历
3.redo log和undo log在数据库崩溃恢复时的作用
MySQL 崩溃
     ↓
重新启动
     ↓
通过 redo log 重做必要的数据页修改
     ↓
通过 undo log 回滚未提交的事务
     ↓
恢复数据一致性
4.怎么加锁读取
关闭自动提交set autocommit=0;   
然后SELECT * FROM emp WHERE id = 1 FOR UPDATE;   --for update加锁
5.如何排查一条慢sql
首先根据慢查询日志定位耗时较长的sql，然后使用explain分析执行计划，检查是否使用合理的索引，是否存在大量回表、全表扫描和额外排序。同时检查数据库锁等待、长事务、连接数以及cpu、内存、磁盘I/O等资源的使用情况。定位原因并优化后，通过相同条件下的性能测试验证效果
6.一个接口从200ms变成5s，该怎么排查
首先用curl确认问题范围，判断是单个接口还是多个接口异常，并在相同环境下进行复现。
然后tail -  f通过应用日志、网络耗时分析和调用链追踪，定位耗时集中在哪个环节。
如果确认瓶颈位于数据库，则通过慢查询日志定位具体 SQL，SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
使用 EXPLAIN 分析执行计划，同时排查锁等待（SELECT * FROM performance_schema.data_lock_waits;
SELECT * FROM information_schema.innodb_trx;
SHOW ENGINE INNODB STATUS\G  -- 最近死锁）、连接池耗尽（SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';
SHOW FULL PROCESSLIST;）和数据库资源占用问题。
最后根据原因提出优化建议，并通过回归测试和性能对比验证问题是否解决。


