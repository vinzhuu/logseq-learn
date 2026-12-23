tags:: [[IPC]]
---

- ## 经典 IPC 模型
	- | 基本通信模型 | 核心语义 | 基本操作 |
	  |---|---|---|
	  | [[Shared Memory]]（共享内存） | 通过 **共享变量（Shared Variable）** 交换信息 | Read / Write |
	  | [[Message Passing]]（消息传递） | 通过 **消息通道（Message Channel）** 交换信息 | Send / Receive |
- ## 抽象的通信模型
	- 二者都是抽象的通信模型，只描述语义，不涉及具体的物理实现。
		- 参考：[Randomized distributed algorithms](https://www.cs.yale.edu/homes/aspnes/classes/469/notes.pdf#page=331)
		- 共享内存：
			- > an abstraction of multi-core CPUs and systems with a common memory bus.
			  对多核 CPU 以及具有公共内存总线的系统的一种抽象。
		- 消息传递：
			- > an abstraction of packet-based computer networks.
			  对基于数据包的计算机网络的一种抽象。
	- 二者对信息的抽象不同：
		- 共享内存：将信息抽象为 **可以被访问和修改的状态（State）**
		- 消息传递：将信息抽象为 **一次次独立的通信事件（Event）**
- ## 共享内存与消息传递互相模拟
	- ==二者可以互相模拟实现。==
		- 参见: [SharedMemoryVsMessagePassing](https://www.cs.yale.edu/homes/aspnes/pinewiki/SharedMemoryVsMessagePassing.html)
- ## 参考
	- [Processes](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/3_Processes.html)
	  logseq.order-list-type:: number