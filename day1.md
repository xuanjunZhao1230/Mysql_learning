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

