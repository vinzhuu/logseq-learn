tags:: [[Java Map]] 
---

- ## HashMap 与 Hashtable
	- | 对比项 | `HashMap` | `Hashtable` |
	  | ---- | ---- | ---- |
	  | 线程安全性 | 非线程安全 | 线程安全，内部方法基本都使用 `synchronized` 修饰 |
	  | 效率 | 没有同步开销，通常效率更高 | 同步开销较大，通常效率较低，现已基本淘汰 |
	  | `null` key | 允许，但最多只能有一个 | 不允许，否则抛出 `NullPointerException` |
	  | `null` value | 允许，可以有多个 | 不允许，否则抛出 `NullPointerException` |
	  | 默认初始容量 | 16 | 11 |
	  | 扩容规则 | 通常扩容为原容量的 2 倍 | 扩容后的容量为原容量的 `2n + 1` |
	  | 指定初始容量 | 会调整为大于等于指定容量的最小 2 的幂次方 | 直接使用指定的容量 |
	  | 底层数据结构 | JDK 8 以后采用“数组 + 链表 + 红黑树” | 采用“数组 + 链表”，没有红黑树机制 |
	  | 冲突严重时的处理 | 链表长度达到 8 且数组长度至少为 64 时，链表树化；如果数组长度小于 64，则优先扩容 | 不支持链表树化 |
	  | 哈希值处理 | 将 `hashCode()` 的高 16 位与低 16 位进行异或，减少哈希冲突 | 基本直接使用 key 的 `hashCode()` |
	- ==最佳实践:==
		- 单线程场景使用 `HashMap` , 并发场景通常使用 `ConcurrentHashMap` .
		  logseq.order-list-type:: number
		- `Hashtable` 属于遗留类，新代码中一般不建议使用.
		  logseq.order-list-type:: number
- ## HashMap 与 LinkedHashMap
	-
- ## 参考
	- [JavaGuide - HashMap 和 Hashtable 的区别](https://javaguide.cn/java/collection/java-collection-questions-02.html#%E2%AD%90%EF%B8%8F-hashmap-%E5%92%8C-hashtable-%E7%9A%84%E5%8C%BA%E5%88%AB)
	  logseq.order-list-type:: number