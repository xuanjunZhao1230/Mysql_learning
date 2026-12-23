Day 8
MVCC实现原理
RC隔离级别下每次执行快照读都生成readview，同一事务可以有多个readview 

![MySQL 笔记截图](assets/file-20261223093511964.png)


RR隔离级别下，仅在每个事务中第一次执行快照读时生成readview，后续该事务中复用该readview，每个事务最多只有一个readview

![MySQL 笔记截图](assets/file-20261223102256972.png)

m_ids:操作同一条记录的当前未提交的事务（活跃事务）
min_trx_id:最小事务编号
man_trx_id:最大事务预编号=最大事务编号+1
creator_trx_id:生成该readview的事务编号

readview访问规则怪谈：
1. trx_id < min_trx_id 可以访问
2. trx_id == creator_trx_id 可以访问
3. trx_id >= max_trx_id 不可以访问
4. min_trx_id < trx_id < max_trx_id && trx_id not in m_ids 可以访问（说明介于范围内的事务已经提交了，可以访问）

错误日志
show variables like '%log_error%'

二进制日志bin log:
记录了所有的DDL（创建）语句和DML（增删改）语句，但不包括数据查询语句（bin log只记录变化，不记录数据库完整信息）

![MySQL 笔记截图](assets/file-20261223104717622.png)

作用：灾难时的数据恢复；mysql的主从复制

主从复制（主库和从库不一定一样）
主从复制是指将数据库的DDL和DML操作通过二进制日志传到从库服务器中，然后在从库上对这些日志重新操作（也叫重做），从而使得从库和主库的数据保持一致
作用：主库出现问题，可以快速切换到从库提供服务；实现读写分离，降低主库的访问压力；可以在从库中执行备份，以避免备份期间影响主库服务
主从复制原理：首先进行主库全量备份（mysqldump），把主库的所有数据导入从库。之后因为主库所有数据变更都记录在bin log中，所以从库的IOthread线程会读取主库的bin log并写入自身的Relay log（中继日志），从库的SQLthread线程会读取中继日志的数据变化并在从库中执行语句以达到同步的目的

![MySQL 笔记截图](assets/file-20261223112445819.png)


读写分离：写入连接主库，读取连接从库，中间通过Mycat连接，这样可以减小单台数据库的压力

![MySQL 笔记截图](assets/file-20261223112908930.png)


