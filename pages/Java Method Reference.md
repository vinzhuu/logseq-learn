tags:: [[Java Syntax]] 
---

- ``` java
  // Lambda Expression（Lambda 表达式）
  Predicate<String> p = s -> s.isEmpty();
  
  // Method Reference（方法引用）
  Predicate<String> p = String::isEmpty;
  ```
-