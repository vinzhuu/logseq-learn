tags:: [[LLM]]
---

- ## LLM 参数
	- Temperature：
	- Top-p / Top-k
	- Max Tokens
- ## Token & Tokenizer
	-
- ## Context Window
	- 总 Token 上限：
	- ![image.png](../assets/image_1796899298606_0.png)
- ## Prompt
	- | 要素 | 作用 | 常见表述 |
	  | ---- | ---- | ---- |
	  | Role（角色） | 告诉模型该用哪个领域的知识和语气 | “你是一位 10 年经验的 Java 架构师” |
	  | Task（任务） | 说明要完成什么动作 | “请评审以下代码的性能问题” |
	  | Context（上下文） | 补充和任务相关的背景 | “当前线上 QPS 2000，响应时间超 500ms” |
	  | Format（格式） | 规定输出长什么样 | “输出 JSON，包含 bottleneck、solution 两个字段” |
-
-
- ## 参考
	- https://javaguide.cn/ai/ai-core-concepts.html#prompt
	  logseq.order-list-type:: number