# 02: 候选客户筛选（SQL-A / SQL-B 并集，前一自然日窗口）

**What to build:** 只产出「候选客户 ID + 命中信号」的取数口径，不做任何异常结论。运营/调度侧拿到的是一个可直接观测的候选清单：谁因为「付款后无有效采购记录」（信号 A）或「采购时效 >30min / 下单后未付款」（信号 B）被纳入本轮分析。口径见 spec「候选客户筛选」节，两条 SQL 原文以该节为准。

- **SQL-A（付款信号）**：`orders` INNER JOIN `orders_goods`，扫 `orders.crt_time` 落在窗口；命中 `third_order_id` 为 null 或 `< 10000000000000`。
- **SQL-B（履约信号）**：`purchase_order_batch` INNER JOIN `purchase_order_batch_goods` INNER JOIN `orders`，扫 `purchase_order_batch.crt_time` 落在窗口；命中任一：订单创建→采购下单 >30min / `payment_time is null` / 采购下单→采购付款 >30min。
- **窗口**：前一自然日 `00:00:00 ~ 23:59:59`，**左闭右开** `[dayStart, dayEnd)`；参数化传入，禁止硬编码日期。
- **并集**：`SQL-A ∪ SQL-B` 的 `distinct customer_id`，并记录命中信号 A/B/AB。
  > 信号**不写进 MQ 消息体**（契约：消息体仅 `customerId`）。07 投递只需客户 ID；`stuck_types` 由消费端（03/04 聚合阶段）按来源表重算后落库，`input_text` 中的信号文本同样由该阶段从来源表得出。
- **规模**：候选不设上限；SQL **分批拉取**，避免单次大结果集（分批大小见 01 常量位）。
- **只读**：只查 tenant 库，不写入。

**契约引用:** [contract.md §1（响应包装）§4（命中信号 A/B/AB → `stuck_types` 映射）](../contract.md)；信号语义与 SQL 窗口以 spec「候选客户筛选」节为准，本工单不新造字段名。

**Blocked by:** 01（独立子模块与只读实体/常量）。

**Status:** ready-for-agent

- [ ] 候选客户清单与口径人工核对一致：A/B 任一命中即入集，A∪B 去重；输出形态对齐 §4 的 `signals` 语义（A/B/AB）
- [ ] 边界样本正确：29 分钟不命中 / 30 分钟不命中 / 31 分钟命中（`>30min` 语义）；`third_order_id` 为 null 与 `<阈值` 均命中，等于阈值不命中
- [ ] 窗口左闭右开：`dayStart` 当天 00:00:00 命中，`dayEnd` 当天 00:00:00 不命中（窗口外不重复计算）
- [ ] 同一客户同时命中 A 与 B 时只出现一条且信号标记为 AB
- [ ] 纯逻辑单测不依赖生产数据（参照工程既有纯逻辑计算/输入查询测试先例）
- [ ] 查询走只读数据源，分批执行，无全表一次性加载
