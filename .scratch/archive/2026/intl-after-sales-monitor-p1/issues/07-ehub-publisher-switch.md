# 07: ehub 发布侧切换（监控保存 → 新交换机新路由键）

**What to build:** ehub 监控保存触发点（SaveHandler.aiAnalyze 等增量发布点）改发 workbench 交换机 `ai.analysis`、路由键 `analysis.monitor.intl-logistics`；老交换机 `exchange_ai_analysis` 上该路由键的绑定与老队列停用，老队列不再有新消息。

**Blocked by:** 05（workbench MQ 增量消费——消费者先活，发布侧再切，避免增量消息丢失）。

**Status:** ready-for-agent

- [ ] 监控保存/同步产生的增量消息出现在新队列并被 workbench 消费落库（S4 联调人工验证）
- [ ] 老队列停用后无新消息进入（管控台观测确认）
- [ ] 发布失败不阻塞监控保存主流程（与旧链路同等容忍度）
- [ ] 消息体为监控单标识（Jackson 序列化），workbench 可直接反序列化
