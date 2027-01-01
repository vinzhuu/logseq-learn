alias:: [[命题]]
tags:: [[Mathematical Logic]]
---

- ## Proposition 是啥
	- > A proposition is a statement (communication) that is either true or false.
	  -- 引自 [Mathematics for Computer Science (revised Wednesday 6th June, 2018)](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf)
	- **命题 (Proposition)** 是一个 **具有确定真假值 (True 或 False)** 的 **语句 (Statement，或译为 陈述/表述)** 。
		- 原文中的 `(communication)` 可以理解为对 `statement` 所属语境的补充说明，即是 **沟通、信息传达** 语境中的 `statement` 。
		- 毕竟 statement 还有编程语言中的「语句」、金融领域中的「对账单」等含义。
	- 比如：
		- “2 + 3 = 5.”  是一个 **真命题** 。
		- “1 + 1 = 3.” 是一个 **假命题** 。
- ## 为什么强调 “具有确定真假值 (True 或 False)”
	- 因为：
		- 有些 **Statement** 没有 **真假性** 。
		  logseq.order-list-type:: number
			- 比如：“为什么是你啊，罗密欧？”、“给我 A 吧！” 。
		- 有些 **Statement** 有 **真假性** ，但是会随环境变化（即 **不是一个确定值** ）。
		  logseq.order-list-type:: number
			- 比如：“现在是五点钟”、“股票明天会涨” 。
	- 上述 **Statement** 都不属于 **Proposition** 。
- ## Roadmap
	- logseq.order-list-type:: number
-