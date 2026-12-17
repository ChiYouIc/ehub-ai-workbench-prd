# 05: workbench MQ 增量消费（新路由键 + 队列 + DLQ）

**What to build:** workbench 声明 `analysis.monitor.intl-logistics` 路由键 + 队列 + DLQ，接 `ai.analysis` 交换机（循客户画像拓扑先例：Jackson 序列化、手动 ack、DLQ 保留路由键）；监听器收到监控单消息 → 调分析服务 → 落新表；业务失败 nack 不重回进 DLQ 留痕。

**Blocked by:** 01（workbench 分析核心链路）。

**Status:** ready-for-agent

- [ ] 消息级验证：向新队列投一条监控单消息 → 新表落一行；消费成功 ack（S1 接缝消息入口）
- [ ] 业务异常消息 → nack 不重回 → DLQ 有留痕（不反复重投烧百炼 token）
- [ ] 队列/绑定/DLQ 声明与既有拓扑约定一致（队列=rk+`.queue`，DLQ=rk+`.dlq`）
- [ ] Modulith 边界测试通过（监听器归 analysis 模块，不破坏模块约束）
