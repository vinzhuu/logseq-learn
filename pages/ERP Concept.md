tags:: [[ERP]]
---

- ## 进销存
	-
- ## 计划管理
	- ### 主生产计划（MPS）
		- ### 主计划
			- 按成品计划
		- ### 生产模式
			- MTS（Make to Stock）：按预测生产
			  logseq.order-list-type:: number
			- MTO（Make to Order）：按订单生产
			  logseq.order-list-type:: number
			- ATO（Assemble to Order）：按订单装配
			  logseq.order-list-type:: number
			- ETO（Engineer to Order）：按工程生产（适用于复杂产品，接单后安工程管理的方法进行生产）
			  logseq.order-list-type:: number
		- ### 独立需求 & 相关需求
			- 独立需求：整机，预测得到
			- 相关需求：整机需要的零件（BOM），通过独立需求计算而来。
	- ### 物料需求计划（MRP）
		- `净需求 = 毛需求 - 现有库存 - 在途 + 安全库存`
		- `可用 = 现有 - 已分配 + 在途 + 在制`
		- 齐套分析
		- 工单、领料单、完工入库单、发货单
- ## 财务管理
	-
	- ### 成本核算
		- 成本三要素：料、工、费
		- 成本 = 直接材料 + 直接人工 + 制造费用
			- 直接材料：直接使用的料
			- 直接人工：直接使用过的人工
			- 制造费用：无法直接归属而需要分摊的成本，如空调、折旧、车间主任工资等。
- ## 研发管理
	- ERP 只管三件事：
		- 物料
		  logseq.order-list-type:: number
		- BOM
		  logseq.order-list-type:: number
		- 工艺路线
		  logseq.order-list-type:: number
	- ### 样品
		-
	- ### 试制
		- EVT
		- DVT：验设计
		- PVT：验产线（良率）
		- MP：量产
	- ### BOM 版本管理
		-
	- ### 工程变更
- ## 供应链管理
	- 信息流、物流、资金流
- ## 生产制造管理
	- 排产：工序
	  logseq.order-list-type:: number
	- 排班：人员
	  logseq.order-list-type:: number