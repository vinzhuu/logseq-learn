tags:: [[Java Class - Object]]
---

- ## equals() 介绍
	- ``` java
	  public boolean equals(Object obj) {
	    return (this == obj);
	  }
	  ```
	- 比较当前对象 "是否 equal to" 指定对象.
- ## equals() 的 Object 实现
	- 直接使用 `==` 进行比较两个对象.
		- 即, 必须保证两者是同一个对象, 才返回 true .
- ## equals() 的约定
	- 参见: [[Identity, Equality & Hash]]
	- 另外加上:
		- 对于任意非 null 引用 `x` , `x.equals(null)` 值为 `false` .
		  logseq.order-list-type:: number
		- 每当重写 `equals()` 时, 必须保证同时重写 `hashCode()` 方法, 以保证:
		  logseq.order-list-type:: number
			- **相等的对象必须有相等的哈希码 (equal objects must have equal hash codes)**
			- 参见: [[Java Class - Object: hashCode()]]
- ## 参考
	- [Java SE 8 - Object#equals-java.lang.Object-](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#equals-java.lang.Object-)
	  logseq.order-list-type:: number
-