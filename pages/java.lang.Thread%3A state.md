tags:: [[java.lang.Thread]]
---

- ## Thread.State
	- Thread.State 是 Thread 内部的枚举类.
		- ``` java
		  public enum State {
		    NEW,
		    RUNNABLE,
		    BLOCKED,
		    WAITING,
		    TIMED_WAITING,
		    TERMINATED;
		  }
		  ```
	- 线程有如下状态:
		- `NEW` : 未启动.
		  logseq.order-list-type:: number
		- `RUNNABLE` : 可运行.
		  logseq.order-list-type:: number
			- 此时, 可能还未真正执行, 因为线程执行需要等待操作系统分配资源 (比如 CPU).
		- `BLOCKED` : 已阻塞 (等待 monitor lock ) .
		  logseq.order-list-type:: number
			- 如下场景, 会使线程进入 `BLOCKED` 状态:
				- 要进入 **同步块/方法 (synchronized block/method)** , 但需等待 monitor lock .
				  logseq.order-list-type:: number
				- 在调用 [[java.lang.Object: wait()]] 之后, 要重新进入 **同步块/方法 (synchronized block/method)** ,  但需等待 monitor lock .
				  logseq.order-list-type:: number
		- `WAITING` : 等待中.
		  logseq.order-list-type:: number
			- 调用如下方法, 会使线程进入 `WAITING` 状态:
				- 不带超时时间参数的 [[java.lang.Object: wait()]] .
				  logseq.order-list-type:: number
				- 不带超时时间参数的 [[java.lang.Thread: join()]] .
				  logseq.order-list-type:: number
				- `LockSupport.park`
				  logseq.order-list-type:: number
		- `TIMED_WAITING` : 超时等待.
		  logseq.order-list-type:: number
			- 调用如下方法, 会使线程进入 `TIMED_WAITING` 状态:
				- [[java.lang.Thread: sleep()]]
				  logseq.order-list-type:: number
				- 带超时时间参数的 [[java.lang.Object: wait()]] .
				  logseq.order-list-type:: number
				- 带超时时间参数的 [[java.lang.Thread: join()]] .
				  logseq.order-list-type:: number
				- `LockSupport.parkNanos`
				  logseq.order-list-type:: number
				- `LockSupport.parkUntil`
				  logseq.order-list-type:: number
		- `TERMINATED` : 已终止.
		  logseq.order-list-type:: number
			- 线程执行完成.
- ## 参考
	- [Java SE 8 - Thread.State](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.State.html)
	  logseq.order-list-type:: number