# 06: MQ 链路与异步消费者（`ehub.ai.stuckpoint` + DLQ）

**What to build:** 把「发消息 → 消费 → 聚合 → LLM → 落库」这条异步链路打通并具备可靠性，使定时任务与手动入口只需投递消息，LLM 调用与落库全部发生在消费者侧。链路形态与可靠性约定见 spec「触发与调度」节。

- **队列拓扑**：**按 [contract.md](../contract.md) §1 锁定的常量实现**——`STUCK_POINT_ROUTING_KEY = "analysis.customer.stuck-point"`、`STUCK_POINT_QUEUE`、`STUCK_POINT_DLQ`（队列=rk+`.queue`、DLQ=rk+`.dlq`），接 `ai.analysis` topic 交换机，Jackson 序列化、**手动 ack**。
  > 说明：spec 表述的 `ehub.ai.stuckpoint` 与工程「路由键即队列名」命名规则不一致，已按契约冻结为对齐命名（不改工程既有规则）。
- **消息体**：按契约 §1 的 `StuckPointMessage(Integer customerId, long submittedAt)` ——**只含 `customerId`**（与工程既有 `CustomerProfileAnalysisMessage` 同构）。`source`/`bizDate`/`signals` **不进消息体**：消费端按当前日期推导「前一自然日」分析窗口，命中信号由 03 聚合阶段按来源表重算。
- **消费逻辑**：复用 03/04/05——聚合最近一天订单 → 组 `input_text` → 调 LLM → upsert 落库；消费者**同时服务**定时任务与指定客户分析两个入口（仅入口不同，消息体一致）。
- **并发度**：`prefetch = 1`（串行消费即可，评审确认）。
- **可靠性**：缺 `customerId` 直接 nack 不重回、进 DLQ 留痕；业务异常 nack 不重回（避免反复烧 token）；消费失败**重试 3 次后进 DLQ**；消费幂等由 upsert 保证；消费时重新查询抢占防重复投递重算。
- **边界**：监听器归本模块，不破坏 modulith 模块约束。

**Blocked by:** 03（聚合 + input_text）、04（LLM 分析）、05（upsert + 抢占）。

**Status:** ready-for-agent

- [ ] 消息级验证：向新队列投一条卡点消息 → 卡点表落一行，消费成功 ack（端到端接缝）
- [ ] 业务异常消息 → nack 不重回 → DLQ 有留痕（不反复重投）
- [ ] 队列/绑定/DLQ 声明与既有拓扑约定一致（按 contract §1 常量）；消息体**只有 `customerId`**（与 `StuckPointMessage` 签名一致），window/signals 由消费端推导与重算
- [ ] 消费幂等：同一条消息重复投递时，表内仍只有一行且结论不重复计算
- [ ] modulith 边界测试通过（监听器归本模块，不破坏分层约束）
- [ ] 两个入口（定时任务、指定客户分析）投递的消息都能被同一消费者正确消费
