alias:: [[Database/Data Communications System]], [[数据库和数据通信系统]]
tags:: [[Database]]
---

- ## DB/DC System 是啥
	- `DB/DC System`, 是 20 世纪 60～70 年代一种典型的 **在线事务处理系统** 架构，即：
		- 将 **数据库管理** 与 **数据通信** 功能结合起来，支持多个用户通过 **远程终端** 对 **共享数据库** 进行访问和业务处理的计算机系统。
	- 主要包含如下两大模块：
		- | 模块 | 全称 | 主要职责 |
		  |---|---|---|
		  | DB | Database | 数据的存储、查询、更新与管理 |
		  | DC | Data Communications | 终端管理、消息收发、消息排队、业务程序调度等 |
	- 典型的代表是：
		- IBM 于 20 世纪 60 年代开发的 **IMS（Information Management System）**。
- ## DB/DC System 示例
	- ![image.png](../assets/image_1798623941938_0.png){:height 408, :width 333}
	- 例如，柜员发起一笔转账业务：
		- 终端向中央主机发送转账请求。
		  logseq.order-list-type:: number
		- DC 模块接收请求，将其放入消息队列。
		  logseq.order-list-type:: number
		- 系统调度相应的转账程序执行。
		  logseq.order-list-type:: number
		- 转账程序通过 DB 模块完成两个账户的余额更新。
		  logseq.order-list-type:: number
		- DC 模块将处理结果返回给终端。
		  logseq.order-list-type:: number
- ## 关于 DC
	- ### 为什么当时强调 DC
		- 在早期计算机系统中，**批处理** 是一种普遍的处理方式。
		- 一个系统是否具备 **与终端进行数据通信、接收并在线处理用户业务请求** 的能力，是区分系统能力的重要维度。
		- 因此当时会专门强调 DC 功能。
	- ### 为什么现在很少说 DC
		- 原因是：
			- **数据通信** 已经成为现代系统的基础能力。
			  logseq.order-list-type:: number
			- DC 的职责，逐渐分散到不同的技术组件中。
			  logseq.order-list-type:: number
				- | 早期 DC 的职责 | 现代系统中承担类似职责的组件 |
				  |---|---|
				  | 网络连接管理 | 操作系统、Netty、Tomcat |
				  | 消息收发 | Netty、Tomcat |
				  | 请求分发 | Spring Cloud Gateway、DispatcherServlet |
				  | 消息排队 | Kafka、RocketMQ |
				  | 执行资源调度 | 线程池、任务调度器 |
				  | 消息可靠性保障 | 消息持久化、确认机制、重试机制 |
- ## 早期 DB/DC System 是否涉及分布式事务
	- 早期典型的 DB/DC System 主要采用 **集中式事务处理** 架构，即：
		- 数据库、消息队列、业务程序以及恢复机制通常由中央主机统一管理。
	- 因此，即使一笔事务同时涉及 **数据库更新** 和 **消息处理** ，也可以通过 **本地事务** 保证不出问题。
- ## 参考
	- AI
	  logseq.order-list-type:: number