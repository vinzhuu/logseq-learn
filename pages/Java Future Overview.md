tags:: [[Java Future]]
---

- ## Future 继承骨架
	- ![mermaid-diagram (1).png](../assets/mermaid-diagram_(1)_1796464552990_0.png)
	- mermaid 源码
	  collapsed:: true
		- ``` mermaid
		  %%{init: {"theme":"base","themeVariables":{"darkMode":true,"background":"#1F252B","primaryColor":"#000000","secondaryColor":"#000000","mainBkg":"#000000","lineColor":"#7A828D","textColor":"#FFFFFF","labelColor":"#FFFFFF","primaryTextColor":"#FFFFFF","edgeLabelBackground":"#000000","fontFamily":"JetBrains Mono, Menlo, monospace"},"themeCSS":".edgeLabel,.edgeLabel p,.edgeLabel span{background-color:#000000!important;color:#FFFFFF!important}.edgeLabel rect,.labelBkg{fill:#000000!important;opacity:1!important}.classLabel .box{fill:#000000!important;opacity:1!important}.classLabel .label{fill:#FFFFFF!important}"}}%%
		  classDiagram
		      direction LR
		  
		      class Future {
		          <<interface>>
		      }
		  
		      class ScheduledFuture {
		          <<interface>>
		      }
		  
		      class RunnableFuture {
		          <<interface>>
		      }
		  
		      class RunnableScheduledFuture {
		          <<interface>>
		      }
		  
		      class CompletableFuture {
		          <<class>>
		      }
		  
		      class FutureTask {
		          <<class>>
		      }
		  
		      class ScheduledFutureTask {
		          <<class>>
		          ScheduledThreadPoolExecutor 内部类
		      }
		  
		      class QueueingFuture {
		          <<class>>
		          ExecutorCompletionService 内部类
		      }
		  
		      class ForkJoinTask {
		          <<abstract class>>
		      }
		  
		      class CountedCompleter {
		          <<abstract class>>
		      }
		  
		      class RecursiveTask {
		          <<abstract class>>
		      }
		  
		      class RecursiveAction {
		          <<abstract class>>
		      }
		  
		      Future <|-- ScheduledFuture : extends
		      Future <|-- RunnableFuture : extends
		      Future <|.. CompletableFuture : implements
		      Future <|.. ForkJoinTask : implements
		  
		      ScheduledFuture <|-- RunnableScheduledFuture : extends
		      RunnableFuture <|-- RunnableScheduledFuture : extends
		  
		      RunnableFuture <|.. FutureTask : implements
		      RunnableScheduledFuture <|.. ScheduledFutureTask : implements
		  
		      FutureTask <|-- QueueingFuture : extends
		      FutureTask <|-- ScheduledFutureTask : extends
		  
		      ForkJoinTask <|-- CountedCompleter : extends
		      ForkJoinTask <|-- RecursiveTask : extends
		      ForkJoinTask <|-- RecursiveAction : extends
		  
		      style Future fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
		      style ScheduledFuture fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
		      style RunnableFuture fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
		      style RunnableScheduledFuture fill:#3C4553,stroke:#59A84B,stroke-width:3px,color:#D4D6D9
		  
		      style ForkJoinTask fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
		      style CountedCompleter fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
		      style RecursiveTask fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
		      style RecursiveAction fill:#3C4553,stroke:#D19A66,stroke-width:3px,stroke-dasharray:6 4,color:#F0D2B6
		  
		      style CompletableFuture fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style FutureTask fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style ScheduledFutureTask fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		      style QueueingFuture fill:#3C4553,stroke:#00A4C7,stroke-width:2px,color:#D4D6D9
		  ```
-