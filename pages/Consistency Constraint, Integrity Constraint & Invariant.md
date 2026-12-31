tags:: [[Consistency Constraint]], [[Integrity Constraint]]
---

- https://ris.utwente.nl/ws/files/6690928/Grefen93integrity.pdf
- ## Consistency Constraint
	- > A system state consists of records and devices with changeable values. 
	  The system state includes assertions about the values of records and about the allowed transformations of the values. 
	  These assertions are called the system consistency constraints.
	  --- 引自 [《The Transaction Concept: Virtues and Limitations》by Jim Gray](https://www.cs.utexas.edu/~rossbach/cs380p/papers/gray81vldb-transaction.pdf)
	- **系统状态（System State）**由具有可变取值的记录和设备组成。
	- **系统状态** 还包含一些 **断言（Assertions）**，这些 **断言** 规定了：
		- 记录的 **取值** 。
		  logseq.order-list-type:: number
		- 以及 **这些取值所允许发生的转换** 。
		  logseq.order-list-type:: number
	- 这些 **断言** 被称为 **系统一致性约束（System Consistency Constraints）**。
-