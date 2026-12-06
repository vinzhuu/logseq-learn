tags:: [[Java Future]]
---

- ## Future 介绍
	- ### Future 代表什么
		- `Future` 代表 **异步计算 (asynchronous computation)** (或称 **异步任务** ) 的结果。
			- **任务的接收方** 在接收 **任务的提交方** 提交的任务后，可以返回一个 `Future` 类型的对象， **任务的提交方** 可用它获取 **任务的执行结果** 或 **取消任务** 。
	- ### 泛型 V
		- 代表 **异步任务计算结果** 的类型。
	- ### Future 提供的方法
		- 它提供了如下方法：
			- 检查任务是否完成。
			  logseq.order-list-type:: number
			- 检查任务是否已取消。
			  logseq.order-list-type:: number
			- 取消任务执行。
			  logseq.order-list-type:: number
			- 等待任务完成，并获取计算结果。
			  logseq.order-list-type:: number
- ## 检查任务是否 已完成 或 已取消
	- ### 检查任务是否完成：isDnoe()
		- ``` java
		  boolean isDone();
		  ```
		- 如果此任务 **已完成** ，则返回 `true` 。
			- ==注意，这里 Java API 文档中 **已完成** 用的词是 completed ，显然会有歧义，直接用 done 多好。==
		- 任务达到 **已完成** 状态，可能是：
			- 正常完成 (NORMAL)
			  logseq.order-list-type:: number
			- 异常结束 (EXCEPTIONAL)
			  logseq.order-list-type:: number
			- 已被取消 (CANCELLED)
			  logseq.order-list-type:: number
			- ==这几个状态名称，来自 [[Java Class - FutureTask]] ==
	- ### 检查任务是否已取消：isCancelled()
		- ``` java
		  boolean isCancelled();
		  ```
		- 如果此任务在 **正常完成 (NORMAL)** 之前 **被取消** ，则返回 `true` 。
			- ==这里原文用的词是： **正常完成 (completed normally)** ，为了避免歧义这里不使用。 ==
	- ### 任务状态与 isDnoe() 和 isCancelled() 的返回值
		- | 任务状态 | `isDone()` | `isCancelled()` |
		  | 正常完成 (NORMAL) | `true` | `false` |
		  | 异常结束 (EXCEPTIONAL) | `true` | `false` |
		  | 已被取消 (CANCELLED) | `true` | `true` |
- ## 取消任务执行：cancel()
	- ### 方法逻辑
		- ``` java
		  boolean cancel(boolean mayInterruptIfRunning);
		  ```
		- **尝试取消** 此任务的执行。
			- 如果任务存在如下情况之一，则无法取消，不做任何操作。
			  logseq.order-list-type:: number
				- 任务 `isDnoe` 。
				  logseq.order-list-type:: number
				- 其他无法被取消的情况。
				  logseq.order-list-type:: number
					- ==实现类可以自行定义==
			- 否则，可以取消，然后 **同步** 做如下操作：
			  logseq.order-list-type:: number
				- 将 `Future` 的状态改为 **已被取消 (CANCELLED)** 。
				  logseq.order-list-type:: number
				- 进行取消操作：
				  logseq.order-list-type:: number
					- 如果任务还未启动，则此任务之后不应再启动。
					  logseq.order-list-type:: number
					- 如果任务已启动，根据传入的 `mayInterruptIfRunning` 决定如何执行：
					  logseq.order-list-type:: number
						- `mayInterruptIfRunning` 为 `true` ，则发出 **中断信号** 以中断任务的执行。
						  logseq.order-list-type:: number
							- 注意：只保证同步 **发出中断信号** ，并不保证同步 **完成中断** ，也不保证最终一定 **中断成功** (即便  `Future` 本身的状态已经是 **已被取消 (CANCELLED)** 了)。
							- ==具体如何 **发出中断信号** ，由实现类决定==
						- `mayInterruptIfRunning` 为 `false` ，则不采取任何措施，任凭任务执行完成。
						  logseq.order-list-type:: number
	- ### 返回值
		- ==文档说：==
			- 如果属于上述 **无法取消任务** 的情况，则返回 `false` 。
			  logseq.order-list-type:: number
			- 否则，可以被取消，返回 `true` 。
			  logseq.order-list-type:: number
				- 如果 `cancel()` 被调用多次，且任务可以被取消，则：
					- 至少有一次 `cancel()` 的返回值必须是 `true` ；
					  logseq.order-list-type:: number
					- 其他的调用返回何值，由具体的实现类决定。
					  logseq.order-list-type:: number
						- ==但是，如果允许返回 `true` ，则与上述 “无法取消任务就返回 `false`” 矛盾 ==
		- ==私以为：==
			- `cancel()` 方法的返回值，并没有设计好，或者说实现类没有遵守最初的设计。
			- 所以，我们在将 `Future` 作为通用接口使用时，更稳妥的做法是：
				- 只把 `cancel()` 当作 **发出取消请求** ；
				  logseq.order-list-type:: number
				- 无视 `cancel()` 的返回值，而只用 `isCancelled()` **查询当前取消状态** 。
				  logseq.order-list-type:: number
- ## 等待任务完成，并获取计算结果：get()
	- ### get()
		- ``` java
		  V get() throws InterruptedException, ExecutionException;
		  ```
		- 如果任务 **已完成**:
		  logseq.order-list-type:: number
			- 如果是 **正常完成** , 则直接返回计算结果.
			  logseq.order-list-type:: number
			- 如果是 **已被取消** , 则抛出 `CancellationException` .
			  logseq.order-list-type:: number
				- 参见: [[java.util.concurrent.CancellationException]]
			- 如果是 **异常结束** , 则抛出 `ExecutionException` .
			  logseq.order-list-type:: number
				- 参见: [[java.util.concurrent.ExecutionException]]
		- 如果任务还在 **执行中** ,  则调用方需等待任务完成:
		  logseq.order-list-type:: number
			- 如果最终是 **正常完成** , 则直接返回计算结果.
			  logseq.order-list-type:: number
			- 如果最终是 **已被取消** , 则抛出 `CancellationException` .
			  logseq.order-list-type:: number
			- 如果最终是 **异常结束** , 则抛出 `ExecutionException` .
			  logseq.order-list-type:: number
	- ### get(long, TimeUnit)
		- ``` java
		  V get(long timeout, TimeUnit unit)
		        throws InterruptedException, ExecutionException, TimeoutException;
		  ```
		- 等待任务完成，并获取计算结果。
			- 如果超过 **给定的时间** 还没执行完成，则抛出 `TimeoutException` 异常。
		- 抛出的异常：
			- logseq.order-list-type:: number
	- ### 如果不关心计算结果，只需要可取消性
		- 如果使用 Future 只是希望获得 **可取消性 (cancellability)** ，则：
			- `get` 方法可以返回 `null` 。
			  logseq.order-list-type:: number
			- 接收计算结果的变量类型使用 `Future<?>` 。
			  logseq.order-list-type:: number
- ## Memory consistency effects
	- 参见: [[Java Concurrency Happens-before]]
- ## 参考
	- [Java SE 8 - Future](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html) ==不要看这个，这个文档描述有点矛盾，Java 17 有修改==
	  logseq.order-list-type:: number
	- [Java SE 17 - Future](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Future.html)
	  logseq.order-list-type:: number
-