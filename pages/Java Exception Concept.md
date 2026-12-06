tags:: [[Java Exception]]
---

- ## Exception (异常)
	- *exception* 是 "exceptional event" 的简称。
	- > An *exception* is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions.
	- **异常 (exception)** 是在程序执行期间发生的 **事件 (event)** ，它会中断程序指令的 **正常流程 (normal flow)** 。
- ## Throwing an exception (抛出异常)
	- 当方法内部发生 **错误 (error)** 时，该方法会创建一个对象并将其交给 **运行时系统 (runtime system)** 。
	- 该对象被称为 **异常对象 (exception object)** ，这个对象包含 **错误 (error)** 的信息, 包括:
		- 错误的类型
		  logseq.order-list-type:: number
		- 错误发生时 **程序的状态 (state of the program)**
		  logseq.order-list-type:: number
	- 上述, 创建 **异常对象 (exception object)** 并将其交给 **运行时系统 (runtime system)** 的过程, 被称为 **抛出异常 (throwing an exception)** 。
- ## Call Stack (调用栈)
	- 方法抛出异常后，运行时系统会尝试寻找可处理该异常的 "东西" 。
	- 可用于处理该异常的 "东西" 的集合，是:
		- 到达 **发生错误的方法** 所调用方法的 **有序列表 (ordered list)** .
		- 这个有序列表,也被称为 **调用栈 (call stack)** .
	- ![call-stack.png](../assets/call-stack_1796538965606_0.png){:height 470, :width 571}
- ## Exception Handler (异常处理器) & Catch the Exception (捕获异常)
	- **调用栈 (call stack)** 中的方法, 可能会包含 **处理异常的代码块** 。
		- 这个代码块称为 **异常处理器 (Exception Handler)** 。
	- **运行时系统 (runtime system)** 会在 **调用栈 (call stack)** 中搜索 **合适** 的 **异常处理器 (Exception Handler)** , 并将 **异常对象 (exception object)** 传递给该处理器.
		- 搜索顺序: 从发生错误的方法开始, 按 **方法被调用的相反顺序** 沿 **调用栈 (call stack)** 向上.
		- 怎么算合适: 抛出的异常对象的类型与 **异常处理器 (Exception Handler)** 可处理的类型匹配
	- 被选中的 **异常处理器 (Exception Handler)** 被称为 **捕获了该异常 (catch the exception)** .
		- ![image.png](../assets/image_1796545068853_0.png){:height 253, :width 389}
	- 如果 **运行时系统 (runtime system)** 搜索了调用栈上的所有方法, 仍未找到合适的 **异常处理器 (Exception Handler)** , **运行时系统 (runtime system)** 就会终止 (进而, 程序也会终止) .
- ## 参考
	- [Java Tutorials - Exceptions - What Is an Exception?](https://docs.oracle.com/javase/tutorial/essential/exceptions/definition.html)
	  logseq.order-list-type:: number
	- [dev.java - Exceptions - What Is an Exception?](https://dev.java/learn/language/annotations-exceptions/exceptions/what-is-an-exception/)
	  logseq.order-list-type:: number
-