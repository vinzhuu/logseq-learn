tags:: [[Java Concurrency]], [[Java Happens-before Order]] 
---

- ## synchronized, volatile, Thread.start() & Thread.join()
	-
- ## java.util.concurrent 及其子包中的 API
	- | 先 |  | 后 |
	  | --- | --- | --- |
	  | 在将 `Runnable` 提交到 `Executor` 之前，线程中执行的操作 | `happen-before` | `Runnable` 的执行 |
	  | 在将 `Callable` 提交到 `ExecutorService` 之前，线程中执行的操作 | `happen-before` | `Callable` 的执行 |
	  | 由 `Future` 表示的异步计算所执行的操作 | `happen-before` |  另一个线程中通过 `Future.get()` 检索结果之后的操作 |
- ## 参考
	- [Java SE 8 - Package java.util.concurrent#MemoryVisibility](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html#MemoryVisibility)
	  logseq.order-list-type:: number