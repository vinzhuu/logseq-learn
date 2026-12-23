tags:: [[Distributed System]], [[Cluster]], [[Microservice]]
---

- ## Distributed System
	- ### Tanenbaum 和 Van Steen 的定义（广义）
		- > A distributed system is a collection of autonomous computing elements that appears to its users as a single coherent system. 
		  -- 引自 [A brief introduction to distributed systems](https://www.distributed-systems.net/my-data/papers/2016.computing.pdf?#page=2)
		  分布式系统（Distributed System）是由多个自主的计算单元组成的集合，它在用户看来是一个统一、协调一致的系统。
		- ==两个典型特征：==
			- 分布式系统由多个计算单元组成，每个计算单元都能够独立于其他计算单元而行动。
			  logseq.order-list-type:: number
				- **计算单元（Computing Element）** 通常也被称为 **节点（Node）** 。
				- 一个节点，既可以是一个硬件设备，也可以是一个软件进程。
			- 用户（无论是人还是应用程序）认为自己正在与一个单一的系统打交道。
			  logseq.order-list-type:: number
				- 这意味着，这些自主的节点必须 **以某种方式进行协作** 。
				- 如何建立这种协作关系，正是分布式系统开发的核心问题。
	- ### DISTRIBUTED SYSTEMS Concepts and Design 的定义（狭义）
		- > A distributed system is one in which components located at networked computers communicate and coordinate their actions only by passing messages.
		  -- 引自 [DISTRIBUTED SYSTEMS Concepts and Design Fifth Edition](https://timoday.edu.vn/wp-content/uploads/2021/04/george-coulouris-distributed-systems-concepts-and-design-5th-edition.pdf#page=19)
		  分布式系统是这样一种系统，其中位于联网计算机上的组件 **仅通过消息传递 ( [[Message Passing]] )** 进行通信和协调。
		- ==关于通信和协调的方式：==
			- Tanenbaum 和 Van Steen 的定义，并没有要求必须通过 `Message Passing` 来实现通信的。
			- 通过 `Shared Memory` 进行通信，也可以被称为 `Distributed System` 。
			- 但是，在通常的软件工程语境中，更强调分布式系统是通过 `Message Passing` 进行通信的。
				- ==所以，有如下通俗定义。==
	- ### 通俗定义（狭义）
		- > 分布式系统是，由多个 **独立** 的计算机节点，通过 **网络** 进行通信和协作，对外 **共同提供某种服务** 的系统。
		- ==关键点：==
			- 多个独立的计算机节点：每个节点有自己的执行状态和局部数据，可以单独运行，也可能单独卡住、重启或丢失连接。
			  logseq.order-list-type:: number
				- ==并不要求是物理上独占 CPU、内存和操作系统 ，只要保证可以独立运行就可以。==
				- 节点可以是物理机、虚拟机、容器，也可以只是一个软件进程。
			- 通过网络进行通信和协作：节点之间通过网络（ HTTP、RPC 等方式）交换信息。
			  logseq.order-list-type:: number
			- 对外共同提供某种服务：多个节点共同完成某种业务，对外表现为一个整体。
			  logseq.order-list-type:: number
- ## Cluster
	- ### 论文定义
		- > A cluster is a type of parallel and distributed system, which consists of a collection of inter-connected stand-alone computers working together as a single integrated computing resource.
		  -- 引自 [Cloud computing and emerging IT platforms: Vision, hype, and reality for delivering computing as the 5th utility](https://www.buyya.com/papers/Cloud-FGCS2009.pdf)
		  集群（Cluster）是一种并行与分布式系统，由一组相互连接、能够独立运行的计算机组成。这些计算机协同工作，形成一个统一的计算资源。
	- ### Distributed System VS Cluster
		- | 概念 | 英文原文 | 中文 |
		  | ---- | ---- | ---- |
		  | Distributed System |  a single coherent **system** | 一个统一协调的系统 |
		  | Cluster |  a single integrated **computing resource** | 一个统一整合的计算资源 |
		- `Distributed System` 强调：多个独立计算节点之间的通信与协作。
		  id:: 6b265428-5491-481e-9773-95b91fbe50ab
		- `Cluster` 在此基础上进一步强调：通过统一的 **管理与协调机制** ，将多个节点的计算资源整合成一个逻辑整体。
			- 具体如何管理集群，参见: [[Cluster Management]]
		- 所以：`Cluster` 是一种特殊的 `Distributed System` 。
			- 在现实中，通常一个大型的 `Distributed System` 中会包含多个 `Cluster` 。
- ## Microservice
	- ### James Lewis 和 Martin Fowler 的定义
		- > In short, the microservice architectural style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanisms, often an HTTP resource API. 
		  These services are built around business capabilities and independently deployable by fully automated deployment machinery. 
		  There is a bare minimum of centralized management of these services, which may be written in different programming languages and use different data storage technologies.
		  -- 引自 [Microservices](https://martinfowler.com/articles/microservices.html)
		  微服务架构是一种 **软件架构风格** ，它将单个应用程序开发为一组小型服务。每个服务都运行在自己的进程中，并通过轻量级机制进行通信，通常使用 HTTP 资源 API。
		  这些服务围绕业务能力构建，并且可以通过全自动化的部署机制进行独立部署。
		  这些服务只需要最低限度的集中式管理，可以使用不同的编程语言编写，并采用不同的数据存储技术。
	- ### Distributed System VS Microservice
		- `Distributed System` 强调：多个独立计算节点之间的通信与协作。
		- `Microservice` 是一种 **软件架构风格** ，`Microservice` 架构风格的系统，在 `Distributed System` 基础上，进一步要求：
			- 围绕业务能力划分服务。
			  logseq.order-list-type:: number
			- 服务之间保持松耦合。
			  logseq.order-list-type:: number
			- 各个服务能够独立部署和演进。
			  logseq.order-list-type:: number
- ## 三者区别
	- | 系统架构 | 分布式系统 | 集群 | 微服务 |
	  | 单体应用，部署在一台服务器 | 否 | 否 | 否 |
	  | 单体应用，部署在多台服务器，通过负载均衡对外服务 | 是 | 是 | 否 |
	  | 用户、订单、支付服务分别部署，通过 RPC 通信，每个服务只有一个实例 | 是 | 否 | 是 |
	  | 用户、订单、支付服务分别部署，每个服务都有多个实例 | 是 | 是 | 是 |
	  | Redis Cluster，多个节点分片存储数据 | 是 | 是 | 否 |
- ## 示例
	- ![image.png](../assets/image_1798040623391_0.png){:height 371, :width 306}
	- 会员服务集群：会员服务的多个实例通过负载均衡、故障检测等机制整合请求处理能力，构成会员服务集群。
	- 支付服务集群：支付服务的多个实例同理，构成支付服务集群。
	- 分布式系统：会员服务、支付服务、微信支付系统和银行系统分别管理自己的资源，通过网络协作完成会员购买业务，整个系统属于分布式系统。
	- 微服务架构系统：会员服务、支付服务按业务能力划分，且可以独立部署和演进，组成微服务架构风格的系统。
- ## 参考
	- [分布式系统、集群和微服务有什么区别？](https://javaguide.cn/distributed-system/distributed-system-intro.html#%E5%88%86%E5%B8%83%E5%BC%8F%E7%B3%BB%E7%BB%9F%E3%80%81%E9%9B%86%E7%BE%A4%E5%92%8C%E5%BE%AE%E6%9C%8D%E5%8A%A1%E6%9C%89%E4%BB%80%E4%B9%88%E5%8C%BA%E5%88%AB)
	  logseq.order-list-type:: number
	- AI
	  logseq.order-list-type:: number