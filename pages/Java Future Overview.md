tags:: [[Java Future]]
---

- ## 什么是 Future
	- `Future` 代表 **异步计算 (asynchronous computation)** 的结果。
- ## 泛型 V
	- 代表 **计算结果** 的类型。
- ## Future 提供的方法
	- 它提供了如下方法：
		- 检查计算是否完成：
		  logseq.order-list-type:: number
			- ``` java
			  boolean isDone();
			  ```
		- 等待计算完成，并获取计算结果。
		  logseq.order-list-type:: number
			- ``` java
			  V get() throws InterruptedException, ExecutionException;
			  
			  V get(long timeout, TimeUnit unit)
			          throws InterruptedException, ExecutionException, TimeoutException;
			  ```
			- 如果使用 Future 只是希望获得 **可取消性 (cancellability)** ，则可以
		- 取消计算执行。
		  logseq.order-list-type:: number
			- 一旦计算完成，就不可再取消。
			- ``` java
			  boolean cancel(boolean mayInterruptIfRunning);
			  ```
		- 检查计算是否已取消。
		  logseq.order-list-type:: number
			- ``` java
			  boolean isCancelled();
			  ```
- ## get 方法
	-
- ## Memory consistency effects
	- 参见: [[Java Concurrency Happens-before]]
- ## 参考
	- [Java SE 8 - Future](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html)
	  logseq.order-list-type:: number