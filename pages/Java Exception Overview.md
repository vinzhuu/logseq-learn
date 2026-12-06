tags:: [[Java Exception]]
---

- ## Three Kinds of Exceptions
	- Exception 有如下几种:
		- `Checked Exception` : 除 `Error` , `RuntimeException` 及 `这二者的子类` 之外的异常.
		  logseq.order-list-type:: number
			- 参见: [[Java Checked Exception]]
			- 一个 **编写良好 (well-written)** 的应用程序, 应当 **预见这种异常, 并从中恢复** .
				- (即, 捕获并处理, 以避免程序崩溃或带来不好的体验)
			- 例如:
				- 假设一个应用程序提示用户输入文件名，然后通过将该名称传递给 `java.io.FileReader` 的构造函数来打开文件。
				- 通常，用户提供的是现有且可读的文件的名称，因此 `FileReader` 对象的构造成功，应用程序的执行正常继续。
				- 但有时用户提供的文件名不存在，构造函数会抛出 `java.io.FileNotFoundException` 。
				- 编写良好的程序会捕获此异常并通知用户错误，可能会提示用户输入更正后的文件名。
		- `Unchecked Exception` :
		  logseq.order-list-type:: number
			- `Error` : `Error` 及其子类.
			  logseq.order-list-type:: number
				- 参见: [[Java Error]]
				- 应用程序外部的异常情况，应用程序 **通常无法预见或从中恢复** .
				- 例如:
					- 假设一个应用程序成功打开了一个文件用于输入，但由于硬件或系统故障而无法读取该文件。
					- 读取失败将抛出 `java.io.IOError` 。
					- 应用程序可能会选择捕获此异常, 以便通知用户问题所在, 但程序打印堆栈跟踪并退出也可能是合理的。
			- `Runtime Exception` : `RuntimeException` 及其子类.
			  logseq.order-list-type:: number
				- 参见: [[Java Runtime Exception]]
				- 应用程序内部的异常情况，应用程序 **通常无法预见或从中恢复** .
					- 它们通常表示 **编程错误** ，例如逻辑错误或 API 使用不当 .
				- 例如:
					- 将文件名传递给 `FileReader` 的构造函数, 如果逻辑错误导致将 `null` 传递给构造函数，构造函数将抛出 `NullPointerException` 。
					- 应用程序可以捕获此异常，但消除导致异常发生的错误可能更有意义。
	- 三种异常中, `Checked Exception` 必须遵守 **捕获或声明要求 (Catch or Specify Requirement)** , 否则将无法通过编译.
		- 参见: [[Java Exception Catch-or-Specify Requirement]]
- ## Throwable 核心骨架
	- ![mermaid-diagram (3).png](../assets/mermaid-diagram_(3)_1796548531456_0.png)
	- mermaid 源码
	  collapsed:: true
		- ``` mermaid
		  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
		  classDiagram
		      direction LR
		  
		      class Throwable {
		          <<class>>
		          java.lang
		      }
		  
		      class Error {
		          <<class>>
		          java.lang
		      }
		  
		      class Exception {
		          <<class>>
		          java.lang
		      }
		  
		      class RuntimeException {
		          <<class>>
		          java.lang
		      }
		  
		      Throwable <|-- Error : extends
		      Throwable <|-- Exception : extends
		      Exception <|-- RuntimeException : extends
		  
		      style Throwable fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style Error fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style Exception fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style RuntimeException fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		  ```
	-
- ## 参考
	- [Java Tutorials - Exceptions - The Catch or Specify Requirement](https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html)
	  logseq.order-list-type:: number