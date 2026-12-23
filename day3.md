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


