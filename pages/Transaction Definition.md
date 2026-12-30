tags:: [[Transaction]]
---

- ## Transaction 概念的来源
	- 参考：
		- AI
		  logseq.order-list-type:: number
		- [Online Etymology Dictionary – Transaction](https://www.etymonline.com/word/transaction)
		  logseq.order-list-type:: number
		- [Concurrency Control and Recovery - Michael J. Franklin (Page 5-6)](https://www.cs.cmu.edu/~dga/15-712/F13/papers/franklin97concurrency.pdf)
		  logseq.order-list-type:: number
	- ----
	- 在早期英语中，`Transaction` 曾用于 **法律领域** ，表示：**通过协商解决争议、达成协议或处理某项事务** 。
	  logseq.order-list-type:: number
	- 后来，`Transaction` 也作为 **日常用语** 被使用，表示：**一件办理完成的事情** 。
	  logseq.order-list-type:: number
	- 再后来， `Transaction` 被广泛用在 **商业和金融领域** ， 表示：**一笔独立的业务或交易** 。
	  logseq.order-list-type:: number
	- 到了 1950 年代，`Transaction` 被用在 **商业数据处理领域** ，表示：**一笔需要由计算机处理的业务或业务事件** 。
	  logseq.order-list-type:: number
		- 如：IBM 的 [《305 RAMAC Reference Manual》](https://bitsavers.trailing-edge.com/pdf/ibm/305_ramac/A26-3502-0_305_RAMAC_Reference_Manual_1958.pdf) 大量使用 `Transaction` 这个术语。
	- 到了 1970 年代，随着研究者对 [[DB/DC System]] 中并发控制、故障恢复和数据完整性等问题的系统化研究，现代事务理论逐渐形成。
	  logseq.order-list-type:: number
		- 信息系统中现代事务概念的理论起源，通常可以追溯到 1970 年代初期 Bjork 和 Davies 的研究。
		- 随后，IBM System R 团队等研究者对事务进行了进一步的系统化研究。
		- ==在这一过程中，`Transaction` 逐渐成为一种 **计算机科学抽象** ，被用于 DB/DC System 之外的领域。==
- ## Transaction 概念并不局限于数据库领域
	- 现代 `Transaction` 理论主要形成于 **数据库与事务处理系统领域** ，但事务作为一种 **计算机科学抽象** ，同样适用于其他领域。
	- 按 **应用领域** 区分：
		- 数据库领域：[[Database Transaction]]
		  logseq.order-list-type:: number
		- 文件系统领域：[[File System Transaction]]
		  logseq.order-list-type:: number
		- 并发编程领域：[[Software Transactional Memory]]
		  logseq.order-list-type:: number
		- 计算机体系结构：[[Hardware Transactional Memory]]
		  logseq.order-list-type:: number
	- 按 **事务涉及的资源管理和协调范围** 区分：
		- [[Local Transaction]]
		  logseq.order-list-type:: number
		- [[Distributed Transaction]]
		  logseq.order-list-type:: number
- ## 各方对 Transaction 的定义
	- ### 《Database System Concepts (SEVENTH EDITION)》的定义
		- > A transaction is a unit of program execution that accesses and possibly updates various data items.
		  --- 引自 《Database System Concepts (SEVENTH EDITION)》CHAPTER 17 Transactions
		- **事务** 是一个 **程序执行单元（unit of program execution）** ，它会 **访问并可能更新** 各种数据项（data items）。
	- ### 论文《Concurrency Control and Recovery》的定义
		- > A transaction is a unit of work, possibly consisting of multiple data accesses and updates, that must commit or abort as a single atomic unit.
		  --- 引自 [《Concurrency Control and Recovery》 by Michael J. Franklin](https://www.cs.cmu.edu/~dga/15-712/F13/papers/franklin97concurrency.pdf#page=2)
		- **事务** 是一个**工作单元（Unit of Work）** ，它可能包含 **多次数据访问和更新** 操作，并且必须作为一个原子单元 **整体提交或中止** 。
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
	- ### Jim Gray 的定义
		- > A transaction is a transformation of state which has the properties of atomicity (all or nothing), durability (effects survive failures) and consistency (a correct transformation).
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