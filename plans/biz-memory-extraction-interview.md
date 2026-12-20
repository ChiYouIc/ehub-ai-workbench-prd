# 业务记忆提取（Managed Agent）— 访谈记录

> 特性：`biz-memory-extraction`（工作名）
> 来源：TAPD 需求 1010003【功能需求】实现AI分析、售后、总结流程闭环（https://www.tapd.cn/36062570/prong/stories/view/1136062570001010003）
> 试点域：国际物流监控分析（`analysis/intllogistics`）
> 记录约定：编号一经写出永不重排；`r2` 表示后续修订。

## 背景速览（访谈前代码探索结论）

- 现有流水线：`AnalysisHandler` 契约 → `AnalysisExecutor`（锁 → skipAnalysis → prepare → buildCallInput → `AgentAppInvoker.invoke(appCode, LlmChatRequest)` → resolve → persist）→ 覆盖式落库 `ai_monitor_intl_logistics_analysis`；成功后 MQ 触发售后工作流分析。
- `AgentAppInvoker` 按 `appCode` 经 `AgentAppResolver` 解析 `ai_agent_setting` → `AgentAppClientRouter` 按 kind 路由到 `AgentAppClient` 实现；带 `AgentInvokeHook` 审计广播与 traceId。
- `agent/memory` 模块已封装百炼长期记忆库（`/api/v2/apps/memory/*`，`user_id` 维度，配置 `memory-library-id`），但无业务链路调用。
- workbench 对 Managed Agent 零接入。
- 平台侧 Managed Agent 记忆：内置 Memory Store（文件树 `memstore_`，智能体文件工具读写，带版本/Dreaming）；百炼记忆库（`agentstudio_memory`，事实/技能/画像）。Session 挂载 `resources` 可继承 Agent 级默认。

---

## Q1 记忆归属主体

**问**：「为业务场景创建独立的记忆单元」——记忆单元的归属主体（`entity_id` / 库划分依据）是什么？

**选项**：A 按业务用户（managerId）；B 按业务场景（国际物流监控一个单元，全场景共享经验）；C 按业务对象（客户/订单/渠道）；D 其他。

**建议**：B。核心价值是「LLM 评价分析与事实一致性 → 总结结论 → 下次参考」，是跨工单经验沉淀，天然场景级。

**答**：**B**。

## Q2 平台侧记忆形态选型

**问**：内置 Memory Store（文件型，workbench API 直接写入，智能体文件工具读写，版本可审计）vs 百炼记忆库（`agentstudio_memory`，记忆服务自动抽取，不可控）vs 两者并用。

**建议**：A（内置 Memory Store）。核心产物是需精确写入/读取的「一致性评价结论」。

**答**：**A**。补充：使用文件保存，可拉取到本地保存；确认记忆事实可行后，再手动同步到百炼记忆库，后续分析 agent 自动使用。

## Q3 两阶段记忆流转细节

**问**：Q3.1 本地镜像落点；Q3.2 同步方式；Q3.3 试点期分析 Agent 读取层。

**建议**：Q3.1 本仓库镜像；Q3.2 workbench 提供同步接口/脚本、人工触发；Q3.3 只读正式层。

**答**：
- Q3.1 **不落本地，仅在百炼侧审阅**。
- Q3.2 **workbench 提供同步接口/脚本，人工触发**。
- Q3.3 **只读正式层（确认后才生效）**。
- 补充（r2）：当前只需实现大致流程，操作性不做强要求；保证能分析出结论、将结论输入记忆库、分析 agent 能读取；**不做自动化要求，中间衔接全由人操作**。

## Q4 提炼 Agent 的触发时点与输入范围

**问**：Q4.1 触发方式；Q4.2 输入范围；Q4.3 输入传递方式。

**建议**：Q4.1 人工触发（管理接口）；Q4.2 按时间窗口取近 N 天已完成监控分析（工单原文 + 结构化结论 + 售后实际结局），可配样本上限；Q4.3 上传为 File 资源。

**答**：
- Q4.1 **A 人工触发**。
- Q4.2 **A 按时间窗口**。
- Q4.3 **A 上传为 File 资源**。

## Q5 提炼 Agent 的接入方式与写入方式

**问**：Q5.1 接入方式（独立通道 / 扩展 `AgentAppInvoker` 识别 kind / 独立 service）；Q5.2 智能体由谁创建；Q5.3 结论如何写入记忆（workbench 写 / Agent 自己写）。

**建议**：Q5.1 扩展 `AgentAppInvoker` 按 kind 路由；Q5.2 人工在控制台创建，`agent_id` 配在 `ai_agent_setting`；Q5.3 workbench 写入。

**答**：
- Q5.1 **多实现一个 `AgentAppClient` 来支持**（即 `AgentAppClientRouter` 下按 kind 路由的新实现，`kind=MANAGED_AGENT`；复用 `AnalysisHandler` 流水线、审计 Hook、traceId）。
- Q5.2 **A 人工在百炼控制台创建**，workbench 只记 `agent_id`。
- Q5.3 **两段**：① manager agent 自身记忆——由 agent 自己写入；② 业务记忆库——人工审核前者内容之后上传。

## Q6 两段记忆的细节澄清（修订 Q3）

**问**：Q6.1 业务记忆库形态是否为 Managed Agent 内置 Memory Store；Q6.2 分析 Agent 如何读到记忆（迁 Managed Agent / workbench 读记忆注入 prompt）；Q6.3 同步粒度。

**答**：
- Q6.1 **r2 修正理解**：manager agent 只负责从样本和对照组提取关键结论，并保存到**自己的记忆**中；人工审核该记忆后，再提炼推送到业务记忆库。**manager agent 不读取业务记忆，且其会话是一次性的**。
  - 结合 Q2（A 内置 Memory Store）与 Q6.2 回答，业务记忆库形态为**百炼平台智能体侧配置的记忆**（见 Q7.4 / Q8.1），不再细分 `memstore_` / `agentstudio_memory`。
- Q6.2 **分析 agent 是配置在百炼平台的智能体，它们有提供（记忆）配置**，不展开。
- Q6.3 **B 人工可以编辑后上传**。

## Q7 剩余决策点

**问**：Q7.1 结论格式；Q7.2 提炼批次是否留痕；Q7.3 售后实际结局取数口径；Q7.4 分析 Agent 记忆库 ID 配置来源。

**建议**：Q7.1 自由 Markdown；Q7.2 新增批次表留痕（含时间窗口水位）；Q7.3 从 tenant 库补查；Q7.4 `ai_agent_setting` 配置化。

**答**：
- Q7.1 **A 结构化 JSON**（结论、证据样本、置信度、适用维度等；workbench 校验）。
- Q7.2 **A 留痕**（提炼批次表）。
- Q7.3 **售后最终体现在售后工单上，与当前监控是否关闭不强相关，最终以售后任务的处理情况为准**。
- Q7.4 **百炼平台智能体可以配置，workbench 只负责调用，无需关心配置**。

## Q8 最后确认点

**问**：Q8.1 分析 Agent 记忆挂载归属；Q8.2 现有链路切换策略；Q8.3 结论取回方式；Q8.4 同步接口签名。

**建议**：Q8.1 Agent 级默认 resources；Q8.2 新增 appCode 配置切换；Q8.3 Event 回复校验 + 记忆库审阅；Q8.4 调用方传库 ID。

**答**：
- Q8.1 **A 业务记忆库挂在分析 Agent 的 Agent 级配置上，workbench 调用不传 resources，不感知 `memory_store_id`**。
- Q8.2 **C 新增 appCode**，配置切换决定走哪条。
- Q8.3 **C 两者都做**：Event 回复做校验 + 留痕；记忆库做人工审阅源。
- Q8.4 **B 调用方传库 ID**。
- 补充（访谈方式）：**之后一次只问一个问题**。

## Q9 提炼 Session 收尾

**问**：提炼 Agent 会话一次性（Q6.1），任务结束后 Session 如何处理？A 归档；B 删除；C 不处理。

**建议**：A。事件历史是「结论怎么得出」的审计证据，归档保留但不活跃。

**答**：**A 用完即归档**。

## Q10 提炼 Agent 记忆挂载方式

**问**：Session 级挂载（workbench 传 `resources`，需知道提炼 Agent 的库 ID）vs Agent 级默认挂载（控制台绑定，workbench 不传）。

**建议**：B。与 Q7.4/Q8.1 口径一致，workbench 不维护任何记忆库配置。

**答**：**B Agent 级默认挂载**。

## Q11 `AgentAppClient` MANAGED_AGENT 实现的调用模型

**问**：Session + Event stream 模型如何对齐现有同步 `invoke(appCode, LlmChatRequest) → LlmChatResponse` 契约？A 同步封装不暴露 Session ID；B 暴露 Session 生命周期独立编排；C 同步封装 + 顶层回传 Session ID。

**建议**：C。`AnalysisHandler` 契约不变；Session ID 需留痕（批次表 / 归档 / 人工追溯）；一次性会话语义与同步封装天然匹配。流式超时应抛 `LlmException` 并尝试归档 Session。

**答**：**C**。

## Q12 结论 JSON schema 校验强度

**问**：A 校验 `conclusions` 非空、`statement` 非空、`consistency`/`confidence` 枚举、`evidence[].monitorId` 必须在本批样本内；B 仅校验 JSON 合法 + 非空；C 额外要求 `dimension` 三字段齐全。

**建议**：A。`evidence.monitorId ∈ 本批样本` 把结论锚定在事实上。

**答**：**A**。

## Q13 提炼失败行为

**问**：调用失败（Session 创建 / SSE 超时 / Agent 异常）与解析失败（非 JSON / 空结论 / 证据越界）如何处理？A 批次表记失败状态、不重试；B 自动重试；C 仅日志。

**建议**：A。人工触发，重试由人决定。

**答**：**A**。

## Q14 样本文档内容口径

**问**：每个样本是否采用三段式——① 工单事实文本（`input_text`）② AI 分析结论（结构化列）③ 售后实际结局（补查审批工单表：任务类型/状态/表单/留言/关闭时间，取不到标「无售后任务」）？A 接受；B 不补查 ③；C 其他。

**建议**：A。没有 ③ 无法评价事后一致性；`fillApprovalTaskInfo` 已有取数逻辑可复用。

**答**：**A**。

## Q15 同步目标与现有 `agent/memory` 模块处置

**问**：同步接口写入目标是 A Managed Agent 内置 Memory Store（`POST /memory_stores/{id}/memories`，AgentStudio 域名）；B 复用现有 `agent/memory`（百炼长期记忆库，`user_id` 维度）；C 按库 ID 前缀路由。

**建议**：A。`agent/memory` 的 `user_id` 维度与业务场景记忆模型不匹配，保持不动并在 PRD Out of Scope 中明确。

**答**：**A**。

## Q16 TAPD「智能体」API 的范围

**问**：TAPD 第 1 条列了智能体/会话/文件/记忆四类 API。试点期是否只接会话/文件/记忆写入三类，智能体人工管理？A 接受；B 也要 `agent get` 用于校验配置的 `agent_id` 存在且未归档；C 其他。

**建议**：A（最小）；B 成本低可作可选。

**答**：**B**——试点期也接 `agent get`，用于配置校验。

## Q17 售后工作流链路是否同步切换

**问**：监控分析切到 Managed Agent 后，下游 `IntlLogisticsAfterSalesWorkflowAiAnalysis` 是否也切？A 保持 App 调用不动；B 一起迁；C 其他。

**建议**：A。下游消费落库后的结构化列，不感知上游调用方式。

**答**：**A**。
