tags:: [[ACID]]
---

- https://www.cs.cmu.edu/~dga/15-712/F07/papers/haerder83.pdf
- ## ACID 是啥
	- ACID 是 [[Transaction]]
- ## 总览
	- ACID 中，AID 为事务要具备的特性，C 为事务要达成的结果。
	- 但是，数据库事务只能保证他自己知道的那部分一致性，整个系统的一致性，单靠数据库自己无法达成。
		- 一致性参考: [[Consistency]]
- ## Atomicity
	- 即 [[All-or-nothing Atomicity]] ，关注 “事务执行过程中，发生故障” 的 [[Recovery]] 。
- ## Durability
	- 关注 “事务执行完成后，发生故障” 的 [[Recovery]] 。
- ## Isolation
	- 即 [[Before-or-after Atomicity]] ，关注 [[Concurrency Control]] 。
	-
	- > The property that the effects of a transaction are not visible to concurrent transactions before it commits.
	  -- 引自 [PostgreSQL Glossary - Isolation](https://www.postgresql.org/docs/current/glossary.html#GLOSSARY-ISOLATION)
	  事务的效果在其提交之前对其他并发事务不可见的特性.
	-
	- 事务在进行期间彼此受到保护（隔离）：它们不能相互干扰，也不能看到彼此未提交的数据。
	- 这种隔离通过 **锁机制（Locking Mechanism）** 实现。
		- 在确信事务确实不会相互干扰时，可以调整隔离级别，以降低保护程度来换取 **更高的性能和并发性** 。
- ## Consistency
	- 关注数据的 [[Correctness]]
- ## 参考
	- [MySQL Glossary - ACID](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_acid)
	  logseq.order-list-type:: number
	- [PostgreSQL Glossary - ACID](https://www.postgresql.org/docs/current/glossary.html#GLOSSARY-ACID)
	  logseq.order-list-type:: number