tags:: [[Java Concurrency]] 
---

- ## Roadmap
	- Synchronized:
	  logseq.order-list-type:: number
		- [[]]
		  logseq.order-list-type:: number
		- https://docs.oracle.com/javase/tutorial/essential/concurrency/sync.html
		  logseq.order-list-type:: number
	- Monitor:
	  logseq.order-list-type:: number
		- https://docs.oracle.com/javase/specs/jls/se8/html/jls-17.html#jls-17.1
		- https://docs.oracle.com/javase/specs/jls/se8/html/jls-17.html#jls-17.2
	- monitorenter, monitorexit, ACC_SYNCHRONIZED
	  logseq.order-list-type:: number
		- https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-3.html#jvms-3.14
		- https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-2.html#jvms-2.11.10
	- wait , notify
	  logseq.order-list-type:: number
		- [[java.lang.Object: wait()]]
		  logseq.order-list-type:: number
		- [[java.lang.Object: notify() & notifyAll()]]
		  logseq.order-list-type:: number
	- 底层原理:
	  logseq.order-list-type:: number
		- | 顺序 | 官方源码 | 学习目标 |
		  | 1 | [markWord.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/markWord.hpp?utm_source=chatgpt.com) | 对象头、Mark Word |
		  | 2 | [objectMonitor.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/objectMonitor.hpp?utm_source=chatgpt.com) | Monitor 数据结构 |
		  | 3 | [objectMonitor.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/objectMonitor.cpp?utm_source=chatgpt.com) | Monitor 工作机制 |
		  | 4 | [synchronizer.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/synchronizer.cpp?utm_source=chatgpt.com) | 锁的同步与膨胀管理 |
-