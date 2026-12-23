Day 6
order by优化（其他优化不重要，跳过）：
1.使用索引字段排序效率更高 order by age,phone（extra都using index）
不遵循最左前缀法则时：order by phone,age （extra为using index，using filesort）
2.尽量使用覆盖索引
3.多字段排序，一个升序一个降序，此时需要注意联合索引在创建时的规则

跳过视图、触发器、存储过程

