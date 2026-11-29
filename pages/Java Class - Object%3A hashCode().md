tags:: [[Java Class - Object]]
---

- ## hashCode() 介绍
	- 属于 Native  方法:
		- ``` java
		  public native int hashCode();
		  ```
	- 返回对象的 `hash code` .
		- 这是为了便于使用 `hash table` (哈希表) .
		- 如 [[Java Class - HashMap]] .
- ## hashCode() 的默认实现
	- 默认实现: 将对象的 **内部地址 (internal address)** 转为一个 `integer` .
- ## hashCode() 的约定
	- 有如下 **通用约定 (general contract)** :
		- 在 Java 程序的一次执行期间, 如果两个对象调用 `equals(Object)` 返回 `true` , 那么这两个对象分别调用 `hashCode()` 返回的值也应相等.
		  logseq.order-list-type:: number
			- ==这是为了保证把当前对象放入 Hash 类数据结构后, 该数据结构运行符合预期==
		- 在 Java 程序的一次执行期间, 如果两个对象调用 `equals(Object)` 返回 `false` , 那么这两个对象分别调用 `hashCode()` 返回的值**不要求一定不相等** .
		  logseq.order-list-type:: number
			- ==但最好保证良好的分布性, 以提高哈希表的性能.==
		- 在 Java 程序的一次执行期间, 只要 `equals(Object)` 方法比较的信息没有发生修改, 同一个对象多次调用 `hashCode()` , 必须返回相同的 `int` 值.
		  logseq.order-list-type:: number
			- 因为:
				- 如果 `equals(Object)` 方法比较的信息发生修改, 使用 `equals(Object)` 比较修改前后的自己, 必然返回 `false` .
				- 此时, 并不要求一个对象修改前后的 `hashCode()` 值相等.
				- 所以, 如果计算 `hashCode()` 用的信息刚好是修改的信息, 那么计算出来的值很可能会与之前不同.
			- ==从具体实现来讲:==
				- 一般就是使用 `equals` 方法比较的 **全部或部分信息** 进行计算.
		- 同一个对象, 在 Java 程序的两次不同的执行期间, 调用 `hashCode()` 返回的值不必相等.
		  logseq.order-list-type:: number
- ## 参考
	- [Java SE 8 - Object#hashcode](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode--)
	  logseq.order-list-type:: number