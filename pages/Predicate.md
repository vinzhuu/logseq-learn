alias:: [[谓词]]
tags:: [[Mathematical Logic]] 
---

- ## 什么是 Predicate
	- > A predicate can be understood as a proposition whose truth depends on the value of one or more variables.
	  -- 引自 [Mathematics for Computer Science (revised Wednesday 6th June, 2018)](https://courses.csail.mit.edu/6.042/spring18/mcs.pdf)
	- **谓词 (Predicate)** 可以理解为一个 **真值 (truth)** 取决于 **一个或多个变量取值** 的 [[Proposition]] 。
		- 也即: `Predicate` 是一种特殊的 `Proposition` 。
	- 比如：“n 是一个完全平方数” 就是一个 `Predicate` 。
		- 这个 `Predicate` 可以用 `P` 命名 ，记为：`P(n) ::= “n 是一个完全平方数”`
			- `P(4)` 为 真；`P(5)` 为 假。
		- 可以理解为 `P(n)` 是一个只返回 `True` 或 `False` 的函数。
			- 所以，将 **Predicate** 翻译为 **命题函数/布尔值函数 (boolean-valued function)** 或许更好理解。
			-