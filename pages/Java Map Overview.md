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
	- `Map` : 顶级接口.
		- `AbstractMap` : 为具体 Map 类提供通用实现骨架.
		  logseq.order-list-type:: number
		- `SortedMap` : key 是有序的，并支持范围查询。
		  logseq.order-list-type:: number
			- `NavigableMap` : 可导航能力, 即在有序基础上，还能查找目标 key 前后最接近的元素，以及反向遍历.
			  logseq.order-list-type:: number
		- `ConcurrentMap` : 并发访问能力.
		  logseq.order-list-type:: number
	- `ConcurrentNavigableMap` : 同时组合并发能力和可导航能力
-