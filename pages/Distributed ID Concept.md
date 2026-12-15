tags:: [[Distributed ID]]
---

- ## 分布式 ID 应该满足的要求
	- ==首先，必须满足最基本的要求：**全局唯一** 。==
	- 其次，还应至少满足如下要求：
		- **高性能 (避免影响业务逻辑的执行)：**
		  logseq.order-list-type:: number
			- 低延迟：生成一个 ID 所需的时间短。
			  logseq.order-list-type:: number
			- 高吞吐量：单位时间内能够生成大量 ID。
			  logseq.order-list-type:: number
			- 高资源效率：生成相同数量的 ID，消耗的 **系统资源（CPU、内存、存储、网络等）**少。
			  logseq.order-list-type:: number
		- **高可用 (避免单点故障)**
		  logseq.order-list-type:: number
- ## 生成规则
	- ### 关于业务含义
	-
	-
- ## 参考
	- [分布式 ID 生成方案详解：UUID、Snowflake、号段模式、Leaf 与 Tinyid 对比](https://javaguide.cn/distributed-system/distributed-id.html)
	  logseq.order-list-type:: number
	- AI
	  logseq.order-list-type:: number