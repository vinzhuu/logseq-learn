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
- ## Jim Gray 的定义
	- > A transaction is a transformation of state which has the properties of atomicity (all or nothing), durability (effects survive failures) and consistency (a correct transformation).
- ## 《Designing Data-Intensive Applications》的定义
	- > A transaction is a way for an application to group several reads and writes
	  together into a logical unit.
	  --- 引自《Designing Data-Intensive Applications》CHAPTER 7 Transactions
	- 事务是应用程序将 **多个读写操作** 组合成一个 **逻辑单元（Logical Unit）**的一种方式。
-