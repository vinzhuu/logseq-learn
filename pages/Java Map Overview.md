tags:: [[Java Map]]
---

- ## Map 体系底层类
	- ![mermaid-diagram (2).png](../assets/mermaid-diagram_(2)_1795947241327_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			      }
			  
			      class SortedMap {
			          <<interface>>
			      }
			  
			      class NavigableMap {
			          <<interface>>
			      }
			  
			      class ConcurrentMap {
			          <<interface>>
			      }
			  
			      class ConcurrentNavigableMap {
			          <<interface>>
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			      }
			  
			      Map <|.. AbstractMap : implements
			  
			      Map <|-- SortedMap : extends
			      SortedMap <|-- NavigableMap : extends
			  
			      Map <|-- ConcurrentMap : extends
			      ConcurrentMap <|-- ConcurrentNavigableMap : extends
			      NavigableMap <|-- ConcurrentNavigableMap : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style SortedMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style NavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style ConcurrentMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style ConcurrentNavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  ```
	- 单继承
	  logseq.order-list-type:: number
		- `Map` : 顶级接口.
			- `AbstractMap` : 为具体 Map 类提供通用实现骨架.
			  logseq.order-list-type:: number
			- `SortedMap` : key 是有序的，并支持范围查询。
			  logseq.order-list-type:: number
				- `NavigableMap` : 可导航能力, 即在有序基础上，还能查找目标 key 前后最接近的元素，以及反向遍历.
				  logseq.order-list-type:: number
			- `ConcurrentMap` : 并发访问能力.
			  logseq.order-list-type:: number
	- 多继承
	  logseq.order-list-type:: number
		- `ConcurrentNavigableMap` : 同时组合并发能力和可导航能力
- ## HashMap, LinkedHashMap 等 (仅继承 AbstractMap)
	- ![mermaid-diagram (3).png](../assets/mermaid-diagram_(3)_1795962212184_0.png){:height 402, :width 748}
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			          java.util
			      }
			  
			      class IdentityHashMap {
			          <<class>>
			          java.util
			      }
			  
			      class EnumMap {
			          <<class>>
			          java.util
			      }
			  
			      class HashMap {
			          <<class>>
			          java.util
			      }
			  
			      class LinkedHashMap {
			          <<class>>
			          java.util
			      }
			  
			      class WeakHashMap {
			          <<class>>
			          java.util
			      }
			  
			      class ClassValueMap {
			          <<class>>
			          java.lang.ClassValue 内部类
			      }
			  
			      Map <|.. AbstractMap : implements
			  
			      AbstractMap <|-- IdentityHashMap : extends
			      Map <|.. IdentityHashMap : implements
			  
			      AbstractMap <|-- EnumMap : extends
			  
			      AbstractMap <|-- HashMap : extends
			      Map <|.. HashMap : implements
			  
			      HashMap <|-- LinkedHashMap : extends
			      Map <|.. LinkedHashMap : implements
			  
			      AbstractMap <|-- WeakHashMap : extends
			      Map <|.. WeakHashMap : implements
			  
			      WeakHashMap <|-- ClassValueMap : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style IdentityHashMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style EnumMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style HashMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style LinkedHashMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style WeakHashMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style ClassValueMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
- ## TreeMap 及其内部类 (继承 AbstractMap, 实现 SortedMap 和 NavigableMap)
	- ![mermaid-diagram (4).png](../assets/mermaid-diagram_(4)_1795962418486_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class SortedMap {
			          <<interface>>
			          java.util
			      }
			  
			      class NavigableMap {
			          <<interface>>
			          java.util
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			          java.util
			      }
			  
			      class TreeMap {
			          <<class>>
			          java.util
			      }
			  
			      class TreeMapSubMap["SubMap"] {
			          <<class>>
			          java.util.TreeMap 内部类
			      }
			  
			      class NavigableSubMap {
			          <<abstract class>>
			          java.util.TreeMap 内部类
			      }
			  
			      class AscendingSubMap {
			          <<class>>
			          java.util.TreeMap 内部类
			      }
			  
			      class DescendingSubMap {
			          <<class>>
			          java.util.TreeMap 内部类
			      }
			  
			      Map <|-- SortedMap : extends
			      SortedMap <|-- NavigableMap : extends
			      Map <|.. AbstractMap : implements
			  
			      AbstractMap <|-- TreeMap : extends
			      NavigableMap <|.. TreeMap : implements
			  
			      AbstractMap <|-- TreeMapSubMap : extends
			      SortedMap <|.. TreeMapSubMap : implements
			  
			      AbstractMap <|-- NavigableSubMap : extends
			      NavigableMap <|.. NavigableSubMap : implements
			  
			      NavigableSubMap <|-- AscendingSubMap : extends
			      NavigableSubMap <|-- DescendingSubMap : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style SortedMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style NavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			      style NavigableSubMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style TreeMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style TreeMapSubMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style AscendingSubMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style DescendingSubMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
- ## ConcurrentHashMap 等 (继承 AbstractMap, 实现 ConcurrentMap 和 ConcurrentNavigableMap)
	- ![mermaid-diagram (5).png](../assets/mermaid-diagram_(5)_1795962756389_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class SortedMap {
			          <<interface>>
			          java.util
			      }
			  
			      class NavigableMap {
			          <<interface>>
			          java.util
			      }
			  
			      class ConcurrentMap {
			          <<interface>>
			          java.util.concurrent
			      }
			  
			      class ConcurrentNavigableMap {
			          <<interface>>
			          java.util.concurrent
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			          java.util
			      }
			  
			      class ConcurrentHashMap {
			          <<class>>
			          java.util.concurrent
			      }
			  
			      class ConcurrentSkipListMap {
			          <<class>>
			          java.util.concurrent
			      }
			  
			      class ConcurrentSubMap["SubMap"] {
			          <<class>>
			          ConcurrentSkipListMap 内部类
			      }
			  
			      Map <|-- SortedMap : extends
			      SortedMap <|-- NavigableMap : extends
			  
			      Map <|-- ConcurrentMap : extends
			      ConcurrentMap <|-- ConcurrentNavigableMap : extends
			      NavigableMap <|-- ConcurrentNavigableMap : extends
			  
			      Map <|.. AbstractMap : implements
			  
			      AbstractMap <|-- ConcurrentHashMap : extends
			      ConcurrentMap <|.. ConcurrentHashMap : implements
			  
			      AbstractMap <|-- ConcurrentSkipListMap : extends
			      ConcurrentNavigableMap <|.. ConcurrentSkipListMap : implements
			  
			      AbstractMap <|-- ConcurrentSubMap : extends
			      ConcurrentNavigableMap <|.. ConcurrentSubMap : implements
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style SortedMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style NavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style ConcurrentMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style ConcurrentNavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style ConcurrentHashMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style ConcurrentSkipListMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style ConcurrentSubMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
- ## Collectors 和 Collections 的内部类
	- ![mermaid-diagram (6).png](../assets/mermaid-diagram_(6)_1795963419244_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class SortedMap {
			          <<interface>>
			          java.util
			      }
			  
			      class NavigableMap {
			          <<interface>>
			          java.util
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			          java.util
			      }
			  
			      class SynchronizedMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class SynchronizedSortedMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class SynchronizedNavigableMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class CheckedMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class CheckedSortedMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class CheckedNavigableMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class UnmodifiableMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class UnmodifiableSortedMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class UnmodifiableNavigableMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class EmptyNavigableMap {
			          <<class>>
			          UnmodifiableNavigableMap 内部类
			      }
			  
			      class SingletonMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class EmptyMap {
			          <<class>>
			          java.util.Collections 内部类
			      }
			  
			      class Partition {
			          <<class>>
			          java.util.stream.Collectors 内部类
			      }
			  
			      Map <|-- SortedMap : extends
			      SortedMap <|-- NavigableMap : extends
			  
			      Map <|.. AbstractMap : implements
			  
			      Map <|.. SynchronizedMap : implements
			      SynchronizedMap <|-- SynchronizedSortedMap : extends
			      SortedMap <|.. SynchronizedSortedMap : implements
			      SynchronizedSortedMap <|-- SynchronizedNavigableMap : extends
			      NavigableMap <|.. SynchronizedNavigableMap : implements
			  
			      Map <|.. CheckedMap : implements
			      CheckedMap <|-- CheckedSortedMap : extends
			      SortedMap <|.. CheckedSortedMap : implements
			      CheckedSortedMap <|-- CheckedNavigableMap : extends
			      NavigableMap <|.. CheckedNavigableMap : implements
			  
			      Map <|.. UnmodifiableMap : implements
			      UnmodifiableMap <|-- UnmodifiableSortedMap : extends
			      SortedMap <|.. UnmodifiableSortedMap : implements
			      UnmodifiableSortedMap <|-- UnmodifiableNavigableMap : extends
			      NavigableMap <|.. UnmodifiableNavigableMap : implements
			      UnmodifiableNavigableMap <|-- EmptyNavigableMap : extends
			  
			      AbstractMap <|-- SingletonMap : extends
			      AbstractMap <|-- EmptyMap : extends
			      AbstractMap <|-- Partition : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style SortedMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			      style NavigableMap fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style SynchronizedMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style SynchronizedSortedMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style SynchronizedNavigableMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  
			      style CheckedMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style CheckedSortedMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style CheckedNavigableMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  
			      style UnmodifiableMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style UnmodifiableSortedMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style UnmodifiableNavigableMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style EmptyNavigableMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  
			      style SingletonMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style EmptyMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style Partition fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
- ## Hashtable, Properties 等 (直接实现 Map)
	- ![mermaid-diagram (7).png](../assets/mermaid-diagram_(7)_1795963679245_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class Hashtable {
			          <<class>>
			          java.util
			      }
			  
			      class Properties {
			          <<class>>
			          java.util
			      }
			  
			      class Provider {
			          <<class>>
			          java.security
			      }
			  
			      class AuthProvider {
			          <<abstract class>>
			          java.security
			      }
			  
			      Map <|.. Hashtable : implements
			      Hashtable <|-- Properties : extends
			      Properties <|-- Provider : extends
			      Provider <|-- AuthProvider : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AuthProvider fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style Hashtable fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style Properties fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style Provider fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
- ## 冷门 Map (直接实现 Map, 继承 AbstractMap)
	- ![mermaid-diagram (8).png](../assets/mermaid-diagram_(8)_1795963800116_0.png)
		- mermaid 源码
		  collapsed:: true
			- ``` mermaid
			  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
			  classDiagram
			      direction LR
			  
			      class Map {
			          <<interface>>
			          java.util
			      }
			  
			      class AbstractMap {
			          <<abstract class>>
			          java.util
			      }
			  
			      class RenderingHints {
			          <<class>>
			          java.awt
			      }
			  
			      class Attributes {
			          <<class>>
			          java.util.jar
			      }
			  
			      class StringEnvironment {
			          <<class>>
			          java.lang.ProcessEnvironment 内部类
			      }
			  
			      class AttributeMap {
			          <<class>>
			          java.text.AttributedString 内部类
			      }
			  
			      Map <|.. RenderingHints : implements
			      Map <|.. Attributes : implements
			      Map <|.. AbstractMap : implements
			  
			      AbstractMap <|-- StringEnvironment : extends
			      AbstractMap <|-- AttributeMap : extends
			  
			      style Map fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
			  
			      style AbstractMap fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
			  
			      style RenderingHints fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style Attributes fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style StringEnvironment fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			      style AttributeMap fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
			  ```
-