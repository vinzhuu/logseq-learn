tags:: [[Java Class - System]]
---

- ## identityHashCode() 介绍
	- ``` java
	  // native 方法
	  public static native int identityHashCode(Object x);
	  ```
	- 返回对象的哈希码, 如果是 `null` , 则返回 `0` .
		- 这个值, 与 Object 类的 `hashCode()` 方法返回的值一致, 无论子类是否重写了 `hashCode()` 方法.
		- 参见: [[Java Class - Object: hashCode()]]
- ## 参考
	- [Java SE 8 - System#identityHashCode-java.lang.Object-](https://docs.oracle.com/javase/8/docs/api/java/lang/System.html#identityHashCode-java.lang.Object-)
	  logseq.order-list-type:: number