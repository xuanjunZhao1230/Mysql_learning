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


<font color="#ff0000">Day 1</font> 
启动：net start mysql80
停止：net stop mysql80
连接数据库：mysql -h 127.0.0.1 -P 3306 -u root -p
mysql -u root -p    #不写-h和-P默认如上

*<font color="#ff0000">***DDL-数据库定义语言***</font>*
建库：create database if not exists learning;    #分号要用英文格式的，中文的识别不了会报错，exists不是exist
查看当前处于哪个库中：SELECT DATABASE();

建表：CREATE TABLE tb_user (
    id INT COMMENT '编号',
    name VARCHAR(50) COMMENT '姓名',
    age INT COMMENT '年龄',
    gender VARCHAR(1) COMMENT '性别'
) COMMENT '用户表';

查询表结构;desc tb_user;  #可以看到建表时输入的字段（不够完整）
			show create table tb_user;  #可看到完整建表字段信息

数据类型：int：

![MySQL 笔记截图](assets/file-20261210133010687.png)

age TINYINT UNSIGNED
score DOUBLE(4,1)  #分数最长为4位，最多一位小数
char：

![MySQL 笔记截图](assets/file-20261210133505046.png)

CHAR(10)  #字符占用空间都10，空间换时间
VARCHAR(10) #根据字符数计算占用，最多为10，需要计算占用空间，费时间（时间换空间）
BLOB TEXT

date：

![MySQL 笔记截图](assets/file-20261210134110332.png)

birthday DATE

添加字段：ALTER TABLE emp ADD nickname VARCHAR(20) COMMENT '化名';
修改数据类型或注释：ALTER TABLE emp MODIFY nickname CHAR(20) COMMENT '昵称';
修改字段名和字段类型：ALTER TABLE emp CHANGE nickname username VARCHAR(20) COMMENT '昵称（已修改）'; #modify是change的子集
删除字段: ALTER TABLE emp DROP username;
修改表名:ALTER TABLE emp RENAME TO employee;
删除表:DROP TABLE IF EXISTS tb_user;
删除重建：TRUNCATE TABLE tb_user; #重建之后show依然存在，但是表里没有数据，是一张只有字段的空表

Day 2（增删改和查属于不同类型！）
*<font color="#ff0000">***DML-数据操作语言（增删改）***</font>*
添加数据 
INSERT INTO employee values (2,2,'张无忌','男',18,123456789123456789,'2001-12-30'); #表名后不加字段默认添加所有字段值，需要输入完整
 insert into employee(id,workno,name) values(9,4,'kobe'); #选择添加字段后，未添加的字段会用NULL占位
 修改数据
修改指定数据UPDATE employee SET name='张三丰',age=100 WHERE id=2; #修改符合条件数据的字段值，可修改多个字段
修改所有数据UPDATE employee SET name='张三丰',age=100 #不带where，会修改整张表的数据
删除数据
删除指定数据DELETE FROM employee WHERE id=2；
删除所有数据DELETE FROM employee；

<font color="#ff0000">DQL(数据查询语言)</font>
查询单列是因为查询的频次远高于增删改，且GET是幂等且不会改变原数据，POST不幂等且会改变。
单表查询:

![MySQL 笔记截图](assets/file-20261214094510502.png)

基本查询:SELECT 字段1，字段2 FROM 表名;  #通配符为*
设置别名:SELECT 字段1 AS one FROM 表名;
去重: SELECT DISTINCT 字段列表 FROM 表名;

条件查询：

![MySQL 笔记截图](assets/file-20261214101408182.png)

SELECT * FROM employee WHERE idcard IS NOT NULL; #null不是一个值，不能用=
SELECT * FROM employee WHERE age != 100   #等同于age <> 100
SELECT * FROM employee WHERE age between 0 and 100; #改成between 100 and 0 的话就查不到了
SELECT * FROM employee WHERE age = 18 or age = 20;    等价于 SELECT * FROM employee WHERE age in(18,20);

模糊匹配：LIKE
SELECT * FROM employee WHERE name LIKE '--'; #查询名字两个字符的
 SELECT * FROM employee WHERE idcard LIKE ‘%x’; #查询身份证最后一位是x的

聚合函数：<font color="#ff0000">所有的NULL均不参与计算</font>
count 统计数量
max 最大值
min 最小值
avg 平均值
sum 求和

分组查询（执行顺序where > 聚合函数 > having）:
SELECT 字段列表 FROM  表名 WHERE 条件 GROUP BY 分组字段名 HAVING 分组后过滤条件; #where和having的区别：执行时机不同：where分组前过滤，不满足where条件则不参与分组，而having是分组之后参与过滤；判断条件不同：where不能对聚合函数进行判断，having可以
 SELECT COUNT( * ) FROM emp where age <45 group by workaddress having count( * ) >= 3; #分组之后再进行过滤用having

排序查询(升序asc 降序desc):
SELECT 字段列表 FROM 表名 ORDER BY  字段1 排序方式，字段2 排序方式； #多字段排序时当第一个字段相同时才会根据第二个字段进行排序

分页查询：
SELECT 字段列表 FROM 表名 LIMIT 起始索引，查询记录数;  #起始索引从0开始（起始索引等于（页码数-1）×页展示记录数）
查询第二页员工数据，每页展示10条记录    (2-1)×10=10
SELECT * FROM employee LIMIT 10,10;

DQL语句执行顺序
1.FROM
2.WHERE
3.GROUP BY
4.聚合函数   
5.HAVING
6.SELECT
7.ORDER BY
8.LIMIT

DCL（数据控制语言）
管理数据库用户，控制数据库的访问权限
用户管理

![MySQL 笔记截图](assets/file-20261214131419330.png)

权限控制

![MySQL 笔记截图](assets/file-20261214132442771.png)


**<font color="#ff0000">函数！！！</font>**
字符串函数:

![MySQL 笔记截图](assets/file-20261214133954835.png)

select concat('hello','mysql');  -->  hellomysql
select lower('Hello');  -->  hello
select upper('hello')  -->  HELLO
select lpad('01',5,'-')  -->  ---01
select rpad('01',4,'p')  -->  01pp
select trim('   hello  mysql  ')  -->  hello  mysql  #去除左右两边的空格
select substring('hello mysql',1,5);  --> hello #从第一位开始截取长度为5的字符数量（空格也算一个字符）

数值函数：

![MySQL 笔记截图](assets/file-20261214134902242.png)

select ceil(1.5);  -->  2
select floor(1.8)  -->  1
select mod(3,4)  -->  3
select rand();
select round(2.345,2);  -->  2.34  
生成六位随机验证码：select lpad(round(rand()*1000000,0),6,'0');

日期函数：

![MySQL 笔记截图](assets/file-20261214140332385.png)


流程函数：

![MySQL 笔记截图](assets/file-20261214140514326.png)


<font color="#ff0000">约束(外键很多公司不让用，因为严重影响效率，了解即可)</font>

![MySQL 笔记截图](assets/file-20261214142457018.png)

非空约束：NOT NULL
唯一约束:UNIQUE
主键约束：PRIMARY KEY
默认约束：DEFAULT
检查约束:Check
外键约束:FOREIGN KEY (至少要有两张表)

 create table if not exists user(
 id int primary key auto_increment comment'主键', #id自增
 name varchar(10) not null unique comment'姓名',
 age int check(age>0 and age<=120) comment'年龄', #check
 status char(1) default'1' comment'状态',
 gender char(1) comment'性别'
 ) comment'用户表';
 
 添加外键关联两张表:ALTER TABLE emp ADD CONSTRAINT fk FOREIGN KEY(dept_id) REFERENCES dept(id); #给emp表的dept_id字段添加约束，使其参考关联dept表的id字段（dept是父表，emp是子表，谁有主键谁是主表）可以保证数据的一致性和完整性，不能单独删除某个部门而保留该部门员工信息
 删除外键：ALTER TABLE emp DROP FOREIGN KEY fk #fk是上面起的别名

Day 3
<font color="#ff0000">多表查询（**需要保留某张表里“匹配不上”的记录，就用外连接；只关心两张表能对上的数据，就用内连接**）</font>
 select * from emp,dept;这样写多表查询需要消除无效的笛卡尔积（select * from emp,dept where dept_id=dept.id;(让键对应达到过滤的目的)）

![MySQL 笔记截图](assets/file-20261215111850487.png)

 
 emp：

![MySQL 笔记截图](assets/file-20261215132724833.png)

 内连接：查询两张表的交集部分(显式和隐式执行时一样，但是显式可读性更好，而且不会丢失查询条件on，隐式可能遗忘where导致笛卡尔积)
 表结构：emp，dept    连接条件：emp.dept_id=dept.id
 隐式内连接：SELECT emp.name,dept.name FROM emp,dept WHERE emp.dept_id = dept.id;
 显式内连接：SELECT e.name,d.name FROM emp AS e INNER JOIN dept AS d on e.dept_id=d.id;

外连接：左外连接、右外连接
左外连接：相当于查询左表的所有数据，包含表1和表2的交集
右外连接：同理可得
以下两句等价（前面的是左表）：
SELECT * FROM emp LEFT JOIN dept ON emp.dept_id = dept.id;
SELECT * FROM dept RIGHT JOIN emp ON emp.dept_id = dept.id;

自连接（把一张表看成两张表）：

![MySQL 笔记截图](assets/file-20261215132840879.png)

查询员工直属领导的id：SELECT * FROM emp a ,emp b WHERE a.managerid = b.id;
查询所有员工及其领导的名字，如果没有领导也需要查询出来：
SELECT a.name '员工' ,b.name '领导' FROM emp a LEFT JOIN emp b ON a.managerid=b.id;
联合查询（拼接查询，需要保证字段数一致）：union（去重）      union all（不去重）

子查询（本质是查询语句的嵌套）：
标量子查询:
select * from emp where dept_id = (
    select id from dept where name = '销售部'
);
列子查询：

![MySQL 笔记截图](assets/file-20261215135103370.png)


行子查询：

![MySQL 笔记截图](assets/file-20261215140137255.png)


表子查询（IN）

<font color="#ff0000">事务</font>
事务是一组操作的集合，要么同时成功要么同时失败。
开始事务  -->  操作1 2 3 ... --> 提交事务（失败则回滚事务）
set @@autocommit=0;  #数据库语言默认自动提交，设置autocommit为0则关闭自动提交，设置为手动提交，防止逐行执行

<font color="#ff0000">commit和rollback是二选一的关系即提交后无法回滚，在innodb里sql语法错误不会自动回滚，需要借助python的try，except</font>

![MySQL 笔记截图](assets/file-20261216092620470.png)

START TRANSACTION;或 BEGIN;  #开始事务
select * from account where name = '张三';
update account set money = money - 1000 where name = '张三';
update account set money = money + 1000 where name = '李四';
COMMIT; #必须手动提交以结束一整个事务，这样上面三条操作就归为一个事务了
ROLLBACK； #回滚事务，未提交不等于会自动回滚，没报错的语句已经挂起在事务里了。未提交的事务会占用资源和锁，而且让人以为没生效其实已经半生效了。回滚之后能释放该事务持有的锁，并清理事务占用的相关资源。

事务的四大特性ACID
A：原子性 C：一致性 I：隔离性 D：持久性

并发事务问题
脏读：一个事务读取到另一个事务还没有commit的数据
不可重复读：一个事务先后读取同一条记录，但是两次读取到的数据不同（InnoDB默认隔离级别是可重复读）
幻读：一个事务按照条件查询数据时，没有对应的数据行，但是插入数据时又发现这行数据已经存在（幻读是在解决了不可重复读的基础上出现的，如下图事务A第一次查不到id=1，之后事务B插入id=1，然后事务A准备插入，又发现id=1的已存在，所以再次查询，但是因为可重复读，所以一个事务中两次查询结果一致，依旧查询不到）


![MySQL 笔记截图](assets/file-20261216094048256.png)


事务隔离级别：隔离级别越高越安全，但是效率越低

![MySQL 笔记截图](assets/file-20261216094741389.png)

             读未提交 读已提交 可重复读 串行化
查看事务隔离级别：SELECT @@TRANSACTION_ISOLATION;
设置事务隔离级别：SET TRANSACTION ISOLATION LEVEL {READ COMMITED/...};


<font color="#ff0000">Day4  进阶篇！！！</font>
存储引擎

![MySQL 笔记截图](assets/file-20261216111314722.png)

连接层 -->服务层 -->引擎层（index）-->存储层（系统文件，日志） #存储引擎没有好坏之分，只有适不适合，mysql默认InnoDB
InnoDB：事务，行级锁，外键 

索引
优缺点：

![MySQL 笔记截图](assets/file-20261216114847259.png)

缺点几乎可以忽略

B+tree索引结构：
二叉树的弊端：顺序插入时会退化成链表，查询性能大大降低。大数据量情况下层级较深检索速度慢

![MySQL 笔记截图](assets/file-20261216121839285.png)

B-tree：以一颗最大度数为5的b-tree为例（度数指的是一个节点的子节点个数）
https://www.cs.usfca.edu/~galles/visualization/BTree.html

![MySQL 笔记截图](assets/file-20261216122306433.png)

B+tree：所有数据都存放在叶子节点，非叶子节点只起到索引的作用

![MySQL 笔记截图](assets/file-20261216132653389.png)

hash索引：采用一定的hash算法，将键值换算成新的hash值，映射到对应的槽位上，然后存储在hash表中（多个key的hash值可能会是同一个，这就是哈希冲突，用链表解决哈希冲突，链表过长时每种语言有不同方法）

![MySQL 笔记截图](assets/file-20261216133143037.png)


思考题
为什么InnoDB采用B+tree？
相对于二叉树，层级更少，搜索效率更高；（页存储）
对于B-tree，无论是叶子节点还是非叶子节点都会保存数据，这样导致一页中存储的键值减少，指针跟着减少，要同样保存大量数据，只能增加树的高度，导致性能降低；（非叶子节点不用存储数据，可以存放更多索引键）；
相对于hash索引，更便于范围匹配和排序操作

索引分类

![MySQL 笔记截图](assets/file-20261216134453430.png)

InnoDB中根据索引存储类型又可以分为聚簇索引和非聚簇索引
聚簇索引（必须有，而且只有一个）：将数据存储与索引放到了一块，索引结构的叶子节点保存了行数据
非聚簇索引（可以存在多个）：将数据与索引分开存储，索引结构的叶子节点关联的是对应的主键
聚簇索引选取规则：如果存在主键，主键就是聚簇索引；如果没有主键，就使用第一个UNIQUE索引作为聚簇索引；如果都没有，那么InooDB会自动生成一个rowid作为隐藏的聚簇索引

非聚簇索引下挂的是聚簇索引的id，聚簇索引下挂的是完整的行数据（回表：走二级索引找到主键值，然后根据主键找聚簇索引的行数据。根据聚簇索引查询效率更高，因为不需要回表）

![MySQL 笔记截图](assets/file-20261217100458575.png)

create


慢查询日志：记录了所有执行时间超过指定参数（默认10s）的所有sql语句（默认不开启慢查询日志，需要在配置文件中打开）
show variables like 'slow_query_log';
slow_query_log=1 #开启慢查询日志
long_query_time=2 #设置慢查询时间为2秒，sql执行超过2秒就会记录在案
SELECT @@have_profiling; #查看是否支持profile
SET profiling = 1; #开启profile
show profile; #查看上一条sql的耗时基本情况，可以知道时间都花在哪里了
show profiles; #查看最近几条sql的耗时基本情况
show profile for query query_id;
show profile cpu for query query_id;

explain进行sql性能分析
explain select * from tb_user where name = '白起'; #结果如下，多变关联时会通过中间表，id越大越先被执行，id值相同则从上到下依次执行。 
id越大越先被执行，id值相同则从上到下依次执行。
type表示连接类型，性能由好到差依次为：null,system,const,eq_ref,ref,range,index,all
possible_key：可能用到的索引
key：实际用到的索引
key_len：索引长度（看索引字段长度）
rows:预计需要检查的行数，并非最终返回的记录数量（没什么价值）
filtered：表示预计经过当前表的条件过滤后，保留下来的记录占扫描记录的百分比，越大越好，越大说明过滤越充分

![MySQL 笔记截图](assets/file-20261217134149989.png)


验证索引效率
未建立索引前执行select * 查看耗时，针对字段创建索引：
create index idx_sku_sn on tb_sku(sn);
然后重复select * 再次查看耗时，对比

索引使用
最左前缀法则（where书写顺序可以乱，索引匹配不能断）：最左边的列不能缺少，否则索引全部失效，优化器选择别的查询方式；如果最左边的索引有，但是中间少了一个索引，那么缺失的索引之后的索引都会失效，索引部分失效

不要进行索引列运算，否则索引失效:
explain select * from tb_user where substring(phone,10,2) = '15'; #索引失效

字符串类型（char，varchar）不加单引号，索引会失效

尾部模糊匹配不失效，但是头部模糊会失效，like ‘ab%’（索引生效）                                like ‘%ab’  like ‘%ab%’（索引均失效）

or连接的条件：用or分割开的条件，如果or前的条件中的列有索引，但是后面的列中没有索引，那么涉及到的索引都不会生效!

范围查询时符合要求的数据量太大了，优化器觉得挨个拿二级索引回表不如直接全表扫描，此时索引失效

sql提示：建议mysql使用或者别使用哪个索引use/ignore index（idx_user_age） MySQL不一定听，它内部优化器会选取；
force index(...)强制mysql用哪个索引

覆盖索引：要查的所有内容都在联合索引中，不用回表；如果没有完全覆盖的话依然需要拿id值回表
```
SELECT id, profession, age, status
FROM tb_user
WHERE profession = '软件工程'
AND age = 31; --只查id, profession, age, status，这些已经在联合索引里了，快（idx_age_gender叫联合索引，关注的是有几个字段组成索引，和聚簇索引不一样，聚簇索引关注的是索引叶子节点如何存储数据）

SELECT * FROM tb_user WHERE profession = '软件工程'
AND age = 31; --查询联合索引里没有的，需要回表，慢
```
select count(distinct substring(email,1,5))/count( * )
 from tb_user; #查询并计算区分度，通过不停的试，在区分度和截取长度之间取得平衡（0.95-1之间最合适）
 选择合适的截取长度之后，建立前缀索引：create index idx_email_5 on tb_user(email(5)); #前缀索引以牺牲部分查询能力来节省索引空间
 单列索引:CREATE INDEX idx_name ON tb_user(name);
 联合索引:CREATE INDEX idx_age_name ON tb_user(age,name); 
 每个索引都会创建一棵B+Tree,单列索引每个都会有一棵树，联合索引共用一棵树，叶子结点下挂着id（id为主键），上面的索引建立过程中如果用单列索引会生成3棵树
 
 联合索引通常优于单列索引，但是联合索引并不绝对优于单列索引。联合索引适合多条件组合查询，可以减少扫描行数和回表次数，还能提高覆盖索引的利用率。但是联合索引受到<font color="#ff0000">最左前缀法则</font>（通常把查询频率高的放在左边，依次排开）的限制，同时单个索引的存储空间和维护成本通常更高。因此需要结合实际业务的查询频率、字段区分度、更新频率以及执行计划进行选择。

![MySQL 笔记截图](assets/file-20261218095540089.png)


**等值查询放前面，范围查询尽量放后面**，这样可以让mysql缩小查询范围，因为查询的起始位置定位更准了

***索引设计原则！！！***

![MySQL 笔记截图](assets/file-20261218095728090.png)


Day 5
<font color="#ff0000">sql优化</font>
插入优化
批量插入：INSERT INTO tb_test VALUES(1,'tom'),(2,'jerry')
手动提交事务（不止是插入，其他操作手动提交也算优化）：可以将多次insert操作合并为一次事务提交，减少事务提交次数和磁盘I/O开销，从而提高插入效率
大批量插入数据：不用insert（性能较低），用load加载（不用写sql语句，如下左图）

![MySQL 笔记截图](assets/file-20261218104126273.png)


主键优化：
主键顺序插入：乱序：1,7,2,9,10  顺序：1,2,7,9,10  顺序插入算优化是由mysql的数据存储结构决定的（主键乱序插入可能会出现页分裂的情况）（在InnoDB中，表数据都是根据主键顺序组织存放的，这种存储方式的表称为索引组织表）

页合并：当删除一行记录时，实际上记录并没有被删除，只是记录被标记为删除并且它的空间变得允许被其他记录声明使用（等到所有事务都不需要用该行数据的历史版本的时候会node1.next = node2.next，改变叶子结点的链表并彻底删除该行数据，此时无法rollback了）。页内用单向链表连接，页间用双向链表连接。大量删除后会合并数据页（阈值为50%）

主键设计原则：在满足需求的情况下，尽量降低主键的长度；插入时尽量顺序插入，选择auto_increment自增；尽量不要用uid或身份证号做主键（无序且长）

Day 6
order by优化（其他优化不重要，跳过）：
1.使用索引字段排序效率更高 order by age,phone（extra都using index）
不遵循最左前缀法则时：order by phone,age （extra为using index，using filesort）
2.尽量使用覆盖索引
3.多字段排序，一个升序一个降序，此时需要注意联合索引在创建时的规则

跳过视图、触发器、存储过程

Day 7
锁
全局锁（了解）：对整个数据库加锁，之后所有实例都处于只读状态，后续的DML和DDL，已经更新操作的事务提交语句都将被阻塞（典型场景是做全库备份）
flush tables with read lock;  #加全局锁
mysqldump -uroot -pzxj123 itcast>itcast.sql; #备份
unlock tables; #解锁

表级锁（了解）：读锁、写锁
读锁：lock tables emp read;(所有用户只能读，不能写入)
		unlock tables;
写锁：lock tables emp write;(只有当前客户端可以读写，别人不能读也不能写)
		unlock tables;
元数据锁：系统自动控制，在访问一张表的时候自动加上，主要是为了维护表元数据的数据一致性，在表上有活动事务的时候，不可以对元数据进行写入操作
意向锁：加意向排他锁之后别的语句再加锁会阻塞，共享锁不会

![MySQL 笔记截图](assets/file-20261222092320070.png)


行级锁（重要）：每次操作锁住对应的行数据。锁定粒度最小，发生锁冲突的概率最低，并发度最高。应用在InnoDB存储引擎中
行锁：锁定单个行记录的锁，防止其他事物修改

![MySQL 笔记截图](assets/file-20261222150722380.png)

INSERT UPDATE DELETE自动加排他锁
SELECT 不加锁
SELECT ... LOCK IN SHARE MODE 共享锁
SELECT ... FOR UPDATE 排他锁
1.针对唯一索引进行检索时，对已存在的记录进行等值匹配时，将会自动优化为行锁
2.InnoDB的行锁是针对索引加的锁，不通过索引条件检索数据，那么将对所有记录加锁，此时升级为表锁  例如：begin; update tb_user set status = 4 where name='貂蝉' #name字段不为索引，此时会锁住整张表

间隙锁（范围查询时可用）：锁住索引间的间隙，确保索引记录间隙不变，防止其他事物在这个间隙进行insert，产生幻读。
临建锁：行锁和间隙锁的组合
1.索引上的等值查询（唯一索引，）给不存在的记录加锁时，优化为间隙锁（防止幻读）
例如：
BEGIN;
SELECT * FROM tb_user
WHERE id = 15 FOR UPDATE; #表中没有id为15的记录，此时会锁住10-20的开区间，防止别的事务插入引起幻读
2.索引上的等值查询（普通索引），向右遍历时最后一个值不满足查询条件时，next-key lock退化为间隙锁
例如：
查20，因为是普通索引，所以可以重复：10 --> 20 -->20 --> 30
此时会锁住所有20的行数据，以及（10,20）和（20,30）的区间，这时20-30之间只有间隙锁
3.索引上的范围查询（唯一索引）会访问到不满足条件的第一个值为止，该值不会被锁住

InnoDB引擎
逻辑存储结构（了解）

![MySQL 笔记截图](assets/file-20261222162555812.png)

架构
内存结构：
Buffer Pool（缓冲池）：缓冲池是主内存中的一个区域，里面可以缓存磁盘上经常操作的真实数据，在执行增删改查操作时，先操作缓冲池中的数据（若池中没有，则从磁盘加载并缓存），然后再以一定频率刷新到磁盘，从而减少磁盘I/O，加快处理速度。（假如没有缓冲区，磁盘需要处理大量随机I/O，压力很大）
Change Buffer（更改缓存区,相当于是buffer pool的缓冲区）:
Log Buffer（日志缓冲区）：用来保存要写入磁盘的log日志数据（redo undo），缓冲区中的日志会定期刷新到磁盘中。如果需要增删改多行的事务，增加缓冲区大小可以节省磁盘I/O

事务原理

![MySQL 笔记截图](assets/file-20261222174711785.png)

redo log:记录的是事务提交时数据页的物理修改，是用来实现事务的持久性。由两部分组成：redo log buffer和redo log file（下图两份日志循环写，写入磁盘就清理重写接下来的），前者在内存中，后者在磁盘中。当事务提交之后就会把所有修改信息都存到该日志文件中，用于在刷新脏页到磁盘发生错误时，进行数据恢复使用。

![MySQL 笔记截图](assets/file-20261222175716467.png)

undo log：记录数据被修改前的信息，作用：提供回滚和MVCC


MVCC（多版本并发控制）：指维护一个数据的多个版本，使得读写操作没有冲突，快照读为实现MVCC提供了一个非阻塞读功能。
当前读：读取的记录是最新版本，且要保证在读取时并发事务不能修改当前记录，会加锁。共享锁和排他锁都是当前读。
快照读：简单的select就是快照读，读取的是记录数据的可见版本，有可能是历史数据，不加锁，是非阻塞读。
MVCC实现原理：
三个隐藏字段：
DB_TRX_ID:最近修改事务ID，记录插入这条记录或最后一次修改该记录的事务ID
DB_ROLL_PTR:回滚指针，指向这条记录的上一个版本，用于配合undo log，指向上一个版本
DB_ROW_ID:隐藏主键，如果表结构没有指定主键，将会生成该隐藏字段，有主键的话将不会生成
undo log版本链：不同事务或想同事务对同一条记录的修改会导致该记录的undo log生成一条记录版本链表，链表的头部是最新的旧记录，链表的尾部是最早的旧记录（查询不修改，无undo log）

![MySQL 笔记截图](assets/file-20261223092213346.png)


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


