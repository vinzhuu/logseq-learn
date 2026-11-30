tags:: [[MySQL Index]]
---

- ## 索引的数据结构
	- `BTREE` : B+ 树.
	  logseq.order-list-type:: number
		- 参见: [[B+ Tree]]
	- `HASH` : 哈希.
	  logseq.order-list-type:: number
	- `RTREE` : 空间索引 `SPATIAL INDEX`
	  logseq.order-list-type:: number
		- 参见: [[R-Tree]]
	- 全文倒排结构 : 全文索引 `FULLTEXT INDEX`
	  logseq.order-list-type:: number
- ## Index Types Per Storage Engine
	- | Storage Engine | Permissible Index Types |
	  | ---- | ---- | ---- |
	  | InnoDB | `BTREE` |
	  | MyISAM | `BTREE` |
	  | MEMORY / HEAP | `HASH`, `BTREE` |
	  | NDB | `HASH`, `BTREE` (see note in text) |
-
-
- ## 参考
	- [15.1.15 CREATE INDEX Statement](https://dev.mysql.com/doc/refman/8.4/en/create-index.html)
	  logseq.order-list-type:: number
-