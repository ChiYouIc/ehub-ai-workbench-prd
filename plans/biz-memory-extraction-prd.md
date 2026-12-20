# PRD: 业务记忆提取（Managed Agent 试点 · 国际物流监控）

> 版本：v1.0（草稿）
> 来源：TAPD 需求 1010003【功能需求】实现AI分析、售后、总结流程闭环
> 访谈记录：[biz-memory-extraction-interview.md](./biz-memory-extraction-interview.md)（Q1–Q17，本文以 Qn 溯源）
> 试点域：国际物流监控分析（`analysis/intllogistics`）

## Problem Statement

国际物流监控的 AI 分析（每单给出物流商处理状态、建议动作、异常环节等 6 字段结论）是**一次性、无记忆**的：每次分析只看当前工单的事实文本，不参考历史上同类工单「AI 建议了什么、售后实际怎么处理、事后看是否一致」。业务人员在实践中积累的经验（例如「某渠道发往某国的『运输过久』多数是清关延误而非丢件」）沉淀在人脑里，无法反哺 AI 分析，也无法被审计和复用。

同时，分析结论与售后实际结局之间**没有任何闭环校验**：AI 建议退款的单子最后是否真的退款、AI 判定丢件的是否真的丢件，没人系统地比对过，分析质量只能靠个案体感。

## Solution

引入一个专门用于「提炼记忆」的 Managed Agent（下称**提炼 Agent**），由 workbench 在人工触发下，把一批既往工单的「事实文本 + AI 分析结论 + 售后实际结局」组成对照样本上传给它，让它评价分析与事实的一致性、总结出结构化结论并写入自己的记忆库。人工在百炼侧审阅、编辑确认后，通过 workbench 同步接口把结论推送进**国际物流业务记忆库**；监控分析 Agent（已在百炼侧配置记忆）在后续分析中自动参考，形成「分析 → 售后 → 提炼 → 审核 → 记忆 → 再分析」的闭环。

试点目标是**打通流程、验证记忆对分析质量的提升**，不做自动化：触发、审核、同步均由人操作。

```mermaid
flowchart LR
    subgraph 提炼阶段（人工触发，一次性会话）
        A1[按时间窗口取样本<br/>工单事实 + AI 结论 + 售后结局] --> A2[生成 Markdown<br/>file upload]
        A2 --> A3[创建 Session<br/>挂载文件 + 提炼 Agent 自身记忆 rw]
        A3 --> A4[提炼 Agent 评价一致性<br/>输出结构化结论 JSON<br/>并写入自身记忆]
        A4 --> A5[workbench 校验结论<br/>批次表留痕 → 归档 Session]
    end
    A5 --> B1[人工在百炼侧审阅 / 编辑]
    B1 --> B2[人工触发同步接口<br/>传入库 ID + 路径 + 内容]
    B2 --> C1[(国际物流业务记忆库)]
    C1 -. 挂载 .-> D1[监控分析 Agent<br/>Agent 级记忆配置]
    D1 --> D2[每次分析自动参考记忆]
```

## User Stories

1. 作为**运营人员**，我想要**选择时间窗口手动触发一次记忆提炼**，以便在合适的时点（如一批售后已完结后）沉淀经验，而不依赖自动化节奏。（Q4.1）
2. 作为**运营人员**，我想要**提炼 Agent 把结论写入它的记忆库供我在百炼侧审阅**，以便先验证结论可信、再决定是否进入业务记忆。（Q5.3、Q6.1、Q3.1）
3. 作为**运营人员**，我想要**编辑确认后的结论后通过 workbench 接口上传到业务记忆库**，以便只有经过人审的结论才影响后续分析。（Q6.3、Q8.4）
4. 作为**运营人员**，我想要**每次提炼批次都有记录（窗口、样本数、Session、结论、状态）**，以便追溯「这条记忆来自哪批样本」并避免重复或遗漏提炼。（Q7.2）
5. 作为**运营人员**，我想要**监控分析 Agent 在分析时自动参考业务记忆库**，以便同类工单的分析结论更贴近实际售后处置。（Q6.2、Q8.1）
6. 作为**开发人员**，我想要**在 `ai_agent_setting` 里通过 appCode 配置切换就把监控分析从 App 调用切到 Managed Agent**，以便试点期随时切回、不改代码。（Q8.2）
7. 作为**开发人员**，我想要**Managed Agent 调用对 `AnalysisHandler` 流水线是同步透明的一次性会话**，以便提炼链路与监控分析链路复用同一套调用、审计与 traceId。（Q5.1、Q11）
8. 作为**开发人员**，我想要**提炼 Agent 返回的结论 JSON 经过严格校验（证据样本必须在本批内）**，以便结论被锚定在事实上，不把幻觉写入记忆。（Q7.1、Q12）

## Implementation Decisions

### A. Managed Agent 接入层（Q5.1、Q11、Q16）

- **新增 `AppKind.MANAGED_AGENT`**，新增一个 `AgentAppClient` 实现（`kinds() = {MANAGED_AGENT}`），由现有 `AgentAppClientRouter` 自动路由。`AgentAppInvoker`、`AgentInvokeHook` 审计、traceId、`AnalysisHandler` 流水线**全部复用，不改契约**。
- **`agent_id` 承载**：放 `ai_agent_setting.third_config` JSON（现有 `AgentAppParams.extra` 透出），**不新增表字段**。
- **同步封装一次性会话**：`invoke()` 内部串行完成「file upload（如 `extra.files` 非空）→ session create（带 `extra.resources`）→ event send → event stream 订阅至终态 → 取最终 assistant 文本 + usage → archive」。`LlmChatRequest.extra` 承载 `files[]`（待上传文本）与 `resources[]`（Session 挂载）；`LlmChatResponse.extra` 顶层回传 `sessionId`（批次留痕 / 归档 / 人工追溯用）。
- **调用失败语义**：SSE 超时、Agent 异常终止、事件流错误 → 抛 `LlmException`（与现有 App 调用一致，由 `AgentAppInvoker` 广播 `onError`），并尽力归档已创建的 Session。
- **试点期接入的 API 面**：Session（create / event send / event stream / archive）、File（upload）、Memory Store（memories create，见 D）、Agent（get，用于校验配置的 `agent_id` 存在且未归档）。不接 Agent 创建/更新。
- `invokeStream` 对 MANAGED_AGENT 实现可抛 `UnsupportedOperationException`（试点无需流式对外）。

### B. 监控分析链路切换（Q8.2、Q17）

- **新增 appCode**（如 `monitor_abnormal_international_logistics_ma`），在 `ai_agent_setting` 配 `app_type=MANAGED_AGENT` + `third_config.agent_id`；`MonitorIntlLogisticsAiAnalysis` 的 appCode 由配置/常量决定走哪条，`resolve()` 的 6 字段解析与词表硬校验**不变**。
- **分析 Agent 不传 resources**：业务记忆库挂在分析 Agent 的 Agent 级配置上，workbench 不感知 `memory_store_id`（Q8.1）。
- **售后工作流链路保持 App 调用不动**（Q17）：它消费落库后的结构化列，与上游调用方式无关。

### C. 提炼链路（Q4、Q6、Q9、Q10、Q13、Q14）

- 实现 `AnalysisHandler`（分析键 = 批次 ID），经同一 `AnalysisExecutor` 执行（锁 / 调用 / 解析 / 落库复用）。
- **触发**：管理接口，入参时间窗口 `[from, to]` + 样本上限（可默认）；人工调用。
- **样本取数**：窗口内监控分析**成功**的记录（`run_failed=0`）；每个样本三段式——① 工单事实文本（`input_text`）② AI 分析结论（结构化列）③ 售后实际结局（复用 `fillApprovalTaskInfo` 口径补查审批工单：任务类型/状态/表单/留言/关闭时间；取不到标「无售后任务」）。
- **样本传递**：拼成 Markdown → `file upload` → Session 挂载 `/uploads/...`；提炼 Agent 用文件工具读取。
- **提炼 Agent 记忆**：Agent 级默认挂载（控制台绑定），workbench 创建 Session **不传 resources**（Q10）；Agent 自行写入。
- **结论取回**：以 Event stream 最终 assistant 文本为主路径（校验 + 留痕），Agent 记忆库为人工审阅辅助（Q8.3）。
- **Session 收尾**：结论取回并落库后 archive（Q9）。
- **失败行为**：批次表记 `FAILED` + `fail_type` + `error`，不写记忆、不重试（Q13）。

### D. 结论 JSON 契约与校验（Q7.1、Q12）

```json
{
  "conclusions": [
    {
      "statement": "…",
      "dimension": { "channel": "…", "destinationCountry": "…", "abnormalType": "…" },
      "consistency": "consistent | inconsistent | partially_consistent",
      "evidence": [ { "monitorId": 123, "aiSuggested": ["…"], "actualOutcome": "…" } ],
      "confidence": "high | medium | low",
      "advice": "…"
    }
  ],
  "sampleWindow": { "from": "…", "to": "…", "sampleCount": 42 }
}
```

校验（任一失败即 `PARSE_*` 失败面）：顶层 `conclusions` 非空数组；每条 `statement` 非空；`consistency` / `confidence` 枚举合法；**`evidence[].monitorId` 必须在本批样本集合内**（防幻觉引用）；`dimension` 字段可缺省。

### E. 记忆同步接口（Q6.3、Q8.4、Q15）

- `POST` 管理接口，入参 `{memoryStoreId, path, content}`，写入 Managed Agent **内置 Memory Store**（`POST /memory_stores/{id}/memories`，AgentStudio 域名）。调用方传库 ID；workbench **不维护任何记忆库配置**。
- 现有 `agent/memory` 模块（百炼长期记忆库，`user_id` 维度）**不复用、不改动**。

### F. 提炼批次表（Q7.2、Q9、Q11）

新建 `ai_biz_memory_extract_batch`（workbench 库），字段至少：批次 ID、场景标识（试点固定 `intl_logistics`）、窗口 from/to、样本上限、实际样本数、样本文档 file_id、session_id、结论 JSON（校验通过后原文）、状态（`RUNNING / SUCCESS / FAILED`）、fail_type、run_error、调用 token 审计、创建/更新时间。**同一场景同一时刻至多一个执行中批次**（复用 `RunStateGuard`）。

### G. 配置

- Managed Agent 端点与鉴权：复用 `ehub.ai-workbench.*`（AgentStudio base-url / api-key），**新增配置项而非复用 `memory-library-id`**。
- 提炼 Agent 与分析 Agent 的 `agent_id`：各一条 `ai_agent_setting`（`app_type=MANAGED_AGENT`）。

## Testing Decisions

- **优先级**：① `AgentAppClient` MANAGED_AGENT 实现的会话编排（upload → create → send → stream → archive）与异常路径（超时抛 `LlmException` + 归档）；② 结论 JSON 校验（含 `evidence.monitorId` 越界必拒）；③ 样本三段式取数（含「无售后任务」兜底）；④ appCode 切换不改 `resolve()` 行为。
- **好测试的标准**：测外部行为——给定 `ai_agent_setting` 配置与 HTTP 桩（MockWebServer / WireMock 模拟 AgentStudio），断言 `invoke()` 返回的 text / usage / `extra.sessionId`、archive 被调用、异常类型；不测内部方法调用顺序。
- **先例**：`MonitorIntlLogisticsAiAnalysis` 的 `resolve()` 失败面测试（`PARSE_INVALID_JSON` / `PARSE_VOCAB_VIOLATION`）、`AnalysisExecutor` 的 handler 路由测试、`BailianMemoryClient` 的 RestClient 测试模式。

## Out of Scope

- 自动化触发（定时 / 事件驱动）、自动重试、自动同步（Q3 补充、Q4.1、Q13）。
- Agent 创建/更新的 IaC 或 API 接入（Q5.2、Q16）。
- 现有 `agent/memory` 模块（百炼长期记忆库）的改造或复用（Q15）。
- 售后工作流链路迁移到 Managed Agent（Q17）。
- 记忆文件的本地镜像 / git 单一事实源（Q3.1）。
- 除国际物流监控外的其他业务域接入。
- 对外流式（`invokeStream`）的 MANAGED_AGENT 支持。

## Further Notes

- **最大风险**：监控分析提示词迁移到 Managed Agent 后输出一致性——`resolve()` 的 6 字段 JSON + 词表硬校验对输出格式极敏感，Managed Agent 的文件工具 / 记忆注入可能改变输出风格。建议试点前用 Q8.2 的双 appCode 做一轮样本比对。
- **待核实**：审批工单表中「实际执行动作 / 赔付金额」是否可结构化取出；Q7.3 口径为「以售后任务处理情况为准」，取数在实现期对齐。
- **术语建议**（待入 GLOSSARY）：提炼 Agent（Memory Extraction Agent）、业务记忆库（Business Memory Store）、提炼批次（Extraction Batch）、一次性会话（One-shot Session）。
- 后续演进：记忆检索增强（避免全量挂载）、提炼结论版本对比、多域推广时的场景标识扩展。
