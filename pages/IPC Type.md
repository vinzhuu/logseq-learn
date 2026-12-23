tags:: [[IPC]]
---

- 最经典的两种 IPC 方式：
	- | 基本通信模型 | 核心语义 | 基本操作 |
	  |---|---|---|
	  | [[Shared Memory]]（共享内存） | 通过 **共享变量（Shared Variable）** 交换信息 | Read / Write |
	  | [[Message Passing]]（消息传递） | 通过 **消息通道（Message Channel）** 交换信息 | Send / Receive |
- 二者都是抽象的通信模型，不涉及具体的物理实现。
- 二者的主要区别是：
	- 共享内存：将信息抽象为 **可以被访问和修改的状态（State）**
	- 消息传递：将信息抽象为 **一次次独立的通信事件（Event）**
-
- ## 参考
	- [Processes](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/3_Processes.html)
	  logseq.order-list-type:: number