tags:: [[Java Functional Interface]], [[Predicate]] 
---

- ## Predicate 代表啥
	- `Predicate` 代表只有一个泛型参数的 [[Predicate]] .
- ## Predicate 代码
	- ``` java
	  @FunctionalInterface
	  public interface Predicate<T> {
	      boolean test(T t);
	  
	      default Predicate<T> and(Predicate<? super T> other) {
	          Objects.requireNonNull(other);
	          return (t) -> test(t) && other.test(t);
	      }
	  
	      default Predicate<T> negate() {
	          return (t) -> !test(t);
	      }
	  
	      default Predicate<T> or(Predicate<? super T> other) {
	          Objects.requireNonNull(other);
	          return (t) -> test(t) || other.test(t);
	      }
	  
	      static <T> Predicate<T> isEqual(Object targetRef) {
	          return (null == targetRef)
	                  ? Objects::isNull
	                  : object -> targetRef.equals(object);
	      }
	  }
	  ```
- ## 抽象方法 test(T t)
	- 给定参数，计算这个 `Predicate` 的结果（布尔值）。
- ## 默认方法 and(Predicate<? super T> other)
	- 接收一个 `Predicate` ，返回一个新的 `Predicate` ，其 `test` 方法为：`test(t) && other.test(t)` .
	- ==注意，如果本 `Predicate` 的 `test` 方法计算得 `false` 或抛出异常，则 `other` 不会被计算。==
- ## 默认方法 or(Predicate<? super T> other)
	- 接收一个 `Predicate` ，返回一个新的 `Predicate` ，其 `test` 方法为：`test(t) || other.test(t)` .
	- ==注意，如果本 `Predicate` 的 `test` 方法计算得 `true` 或抛出异常，则 `other` 不会被计算。==
- ## 默认方法 negate()
	- 返回一个新的 `Predicate` ，其 `test` 方法为：`!test(t)` 。
- ## 静态方法 isEqual(Object targetRef)
	- 接收一个对象，返回一个 `Predicate`：
		- 如果这个对象为 `null` ，则其 `test` 方法为: `Objects::isNull` .
		  logseq.order-list-type:: number
		- 如果这个对象不为 `null` ，则其 `test` 方法为: `targetRef.equals(object)` .
		  logseq.order-list-type:: number
	- 也即，返回一个 “判断 `targetRef` 是否与其它对象 **equals**” 的 `Predicate` (两个都为 null 对象被认为相等) 。
- ## 参考
	- [Java SE 8 - java.util.function.Predicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html)
	  logseq.order-list-type:: number