tags:: [[MySQL Store Engine]] 
---

- ## MySQL 都有哪些 Store Engine
	- 执行 `show engines;` 查看
	- ``` zsh
	  mysql> select version();
	  +-----------+
	  | version() |
	  +-----------+
	  | 8.0.31    |
	  +-----------+
	  1 row in set (0.00 sec)
	  
	  mysql> show engines;
	  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
	  | Engine             | Support | Comment                                                        | Transactions | XA   | Savepoints |
	  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
	  | ndbcluster         | NO      | Clustered, fault-tolerant tables                               | NULL         | NULL | NULL       |
	  | CSV                | YES     | CSV storage engine                                             | NO           | NO   | NO         |
	  | ARCHIVE            | YES     | Archive storage engine                                         | NO           | NO   | NO         |
	  | BLACKHOLE          | YES     | /dev/null storage engine (anything you write to it disappears) | NO           | NO   | NO         |
	  | ndbinfo            | NO      | MySQL Cluster system information storage engine                | NULL         | NULL | NULL       |
	  | MRG_MYISAM         | YES     | Collection of identical MyISAM tables                          | NO           | NO   | NO         |
	  | FEDERATED          | NO      | Federated MySQL storage engine                                 | NULL         | NULL | NULL       |
	  | MyISAM             | YES     | MyISAM storage engine                                          | NO           | NO   | NO         |
	  | PERFORMANCE_SCHEMA | YES     | Performance Schema                                             | NO           | NO   | NO         |
	  | InnoDB             | DEFAULT | Supports transactions, row-level locking, and foreign keys     | YES          | YES  | YES        |
	  | MEMORY             | YES     | Hash based, stored in memory, useful for temporary tables      | NO           | NO   | NO         |
	  +--------------------+---------+----------------------------------------------------------------+--------------+------+------------+
	  11 rows in set (0.00 sec)
	  ```
- ## MyISAM 与 InnoDB 的区别
	- | 对比项 | InnoDB | MyISAM |
	  | ---- | ---- | ---- |
	  | 锁粒度 | 支持行级锁和表级锁 | 只支持表级锁 |
	  | 事务 | 支持事务 | 不支持事务 |
	  | 外键 | 支持 | 不支持 |
	  | MVCC | 支持 | 不支持 |
	  | 索引结构 | 使用 B+Tree，数据文件本身就是索引文件 | 使用 B+Tree，但实现方式与 InnoDB 不同 |
	  | 崩溃恢复 | 支持数据库异常崩溃后的安全恢复 | 不支持安全恢复 |
	  | 综合性能 | 通常更强大，适合大多数业务场景 | 功能较少，适用场景有限 |
-