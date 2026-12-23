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

