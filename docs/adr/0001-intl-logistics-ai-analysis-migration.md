# 国际物流监控 AI 分析能力迁移至 ehub-ai-workbench

ehub 单体中的国际物流监控 AI 分析（`AiMonitorAbnormalInternationalLogisticsAnalysisService` 及其 MQ 消费、定时全量、`ai_task_progress` 落库）迁至 ehub-ai-workbench 服务：分析执行、AI 监控分析新表（tenant 库）、提示词（沿用 `ai_analysis_prompt` 表）与分析结果查询接口（含 intIndex 列表查询）全部归 workbench；ehub 仅在监控保存时发增量消息、定时全量扫描也搬 workbench。MQ 对接采用「改发布侧」——ehub 发布点改发 workbench 的 `ai.analysis` 交换机（新路由键 `analysis.monitor.intl-logistics`），老交换机老队列停用，不接老队列不转发桥接。

**Considered Options**（均否决）：

- workbench 直接消费老队列：两套序列化（fastjson/Jackson）与 ack 体系冲突，且老拓扑无 DLQ 保护
- ehub 转发桥接：多一跳、长期多余
- 数据访问走 Feign 聚合接口：ehub 需新建大 VO 接口，而 workbench 已有直连 tenant 库的先例（客户画像），直连只读 mapper 成本更低
- 查询接口留 ehub / ehub 直读新表：跨服务共库读边界模糊；intIndex 按动作筛选需监控表与分析表 join，两表同在 tenant 库，查询整体迁 workbench 一步到位

**Consequences**：

- ehub-web 网关需为国际监控相关查询路由改指向 workbench
- 发布即切换（新提示词输出为新格式，双跑比对意义有限）；切换后对监控存量整体重分析写入新表，稳定后删除 ehub 旧链路代码（AiTaskReveiver 对应消费方法、分析服务、AiReportTask 对应任务），不留双轨
- 售后命中标记（同步 job 落 JSON 快照）仍归 ehub 监控域；workbench 只负责 AI 分析侧

决策溯源：`plans/intl-after-sales-monitor-p1-interview.md` Q28–Q37（2026-09-17）。
