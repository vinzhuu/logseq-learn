tags:: [[Transaction]]
---

- ## 各方对 Transaction 的定义
	- ### 《Database System Concepts (SEVENTH EDITION)》的定义
		- > A transaction is a unit of program execution that accesses and possibly updates various data items.
		  --- 引自 《Database System Concepts (SEVENTH EDITION)》CHAPTER 17 Transactions
		- **事务** 是一个 **程序执行单元（unit of program execution）** ，它会 **访问并可能更新** 各种数据项（data items）。
	- ### Michael J. Franklin 在《Concurrency Control and Recovery》的定义
		- > A transaction is a unit of work, possibly consisting of multiple data accesses and updates, that must commit or abort as a single atomic unit.
		  --- 引自 [《Concurrency Control and Recovery》 by Michael J. Franklin](https://www.cs.cmu.edu/~dga/15-712/F13/papers/franklin97concurrency.pdf#page=2)
		- **事务** 是一个**工作单元（Unit of Work）** ，它可能包含 **多次数据访问和更新** 操作，并且必须 **作为一个原子单元整体提交或中止** 。
	- ### 《Designing Data-Intensive Applications》的定义
		- > A transaction is a way for an application to group several reads and writes together into a logical unit.
		  --- 引自《Designing Data-Intensive Applications》CHAPTER 7 Transactions
		- **事务** 是应用程序将 **多个读写操作** 组合成一个 **逻辑单元（Logical Unit）**的一种方式。
	- ### MySQL 定义
		- > Transactions are atomic units of work that can be committed or rolled back.
		  --- 引自 [MySQL Glossary - ACID](https://dev.mysql.com/doc/refman/8.4/en/glossary.html#glos_acid)
		- **事务** 是 **可以提交或回滚** 的 **原子工作单元 (atomic units of work)** .
	- ### PostgreSQL 定义
		- > A combination of commands that must act as a single atomic command: they all succeed or all fail as a single unit, and their effects are not visible to other sessions until the transaction is complete, and possibly even later, depending on the isolation level.
		  --- 引自 [PostgreSQL Glossary - Transaction](https://www.postgresql.org/docs/current/glossary.html#GLOSSARY-TRANSACTION)
		- 由一组命令组成，这些命令必须像一条具有原子性的命令那样执行：
			- 它们作为一个整体，要么全部成功，要么全部失败。
			  logseq.order-list-type:: number
			- 并且，在事务完成之前，这些命令所产生的影响对其他会话不可见。
			  logseq.order-list-type:: number
				- 根据隔离级别的不同，这些影响甚至可能要到事务完成之后的更晚时刻才对其他会话可见。
	- ### Jim Gray 在 《The Transaction Concept: Virtues and Limitations》的定义
		- > A transaction is a transformation of state which has the properties of atomicity (all or nothing), durability (effects survive failures) and consistency (a correct transformation).
		  --- 引自 [《The Transaction Concept: Virtues and Limitations》by Jim Gray](https://www.cs.utexas.edu/~rossbach/cs380p/papers/gray81vldb-transaction.pdf)
		- **事务** 是一种具有如下特征的 **状态转换 (transformation of state)** ：
			- Atomicity：原子性（要么全部发生，要么全部不发生）
			  logseq.order-list-type:: number
			- Durability：持久性（其产生的影响能够在故障后保留下来）
			  logseq.order-list-type:: number
			- Consistency：一致性（正确的状态转换）
			  logseq.order-list-type:: number
			- ==论文的这块没有提到 Isolation ，但是后面讨论事务并发时，有提到。==
		- > The system provides actions which read and transform the values of records and devices. A collection of actions which comprise a consistent transformation of the state may be grouped to form a transaction.
		  --- 引自 [《The Transaction Concept: Virtues and Limitations》by Jim Gray](https://www.cs.utexas.edu/~rossbach/cs380p/papers/gray81vldb-transaction.pdf)
		- 系统提供了一些 **操作（Actions）** ，用于 **读取和改变** 记录及设备的取值。一组共同构成一次 **一致性状态转换** 的操作，可以被组织起来形成一个 **事务** 。
- ## 为什么需要 Transaction
	-
- ## Transaction 的定义
	- **事务是由一组相关操作组成的逻辑执行单元，这些操作在整体上应当构成一次保持系统一致性的状态转换。**
	- 事务就是：一组符合 **一致性约束** 的操作组成的一个逻辑执行单元。
	-
- Transaction 定义了哪些操作应当被视为一个整体，
- ACID 则进一步描述了这个整体应当具有怎样的行为和性质。
- 原子性是将这种逻辑上的整体性落实到执行结果上的核心语义。
- | 层次 | 描述 |
  |---|---|
  | 事务的逻辑结构 | 将一组相关操作组织为一个逻辑执行单元 |
  | 事务的核心语义 | 原子性（Atomicity） |
  | 事务的并发语义 | 隔离性（Isolation） |
  | 事务的故障后保证 | 持久性（Durability） |
  | 事务的正确性要求 | 一致性（Consistency） |