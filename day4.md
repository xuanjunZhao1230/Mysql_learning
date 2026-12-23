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


