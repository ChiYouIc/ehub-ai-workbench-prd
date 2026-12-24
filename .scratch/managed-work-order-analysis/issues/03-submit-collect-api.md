# 03: 提交与投递接口（内嵌 SDK 调用）

**What to build:** 运营能通过提交接口把一批已办结工单投递给百炼托管 Agent 分析。系统取数、把每个工单组装成 Markdown、直接调百炼 SDK 完成上传 → 批量等可用 → 经 `AgentAppInvoker` 建会话并发指令，立即返回会话 ID 与调用链路 ID；调用轨迹由 `agent` 侧审计链路写入 `ai_agent_invoke_log`（投递成功即终态）。本版本目标是**把提交这段流程打通**，SDK 调用直接写在业务服务里，不做封装、不建独立包。**回收接口不在本工单范围**：2026-12-22 收缩时随终态判定 / 会话归档一并移出，终态改由 `agent.agentsession` 回看接口按会话 ID 实时透传（见 05）。

**Blocked by:** 01 审批任务只读实体与工单取数；02 执行日志复用与工单 Markdown 组装

**Status:** ready-for-agent → 已完成（2026-12-21 实现；2026-12-22 收缩为提交—投递：回收接口 / 记忆库挂载 / 单批上限移出，改经 `AgentAppInvoker` 投递；2026-12-23 收敛：文档对齐代码、`payload` 扩列回退。提交单测 7/7；真实凭证全链路验收待跑，见文末「待验收」）

## 实现记录（2026-12-21 首版；2026-12-22 收缩改造。标「现行口径」的条目为当前代码，其余为首版历史）

- **配置（实现修订）**：Agent / 环境标识读**应用级参数**（`ai_agent_setting` 的 `params`，经 `extra.agentId` / `environmentId`），不进 yml；`apiKey` / `workspaceId` / `region` 在 yml。放 yml 会把按任务指定的标识锁成全局单例。记忆库标识首版从请求 param 传入，**收缩后不再使用**（见下方 `submit` 现行口径）
- **VO**：首版 `SubmitParam` / `SubmitResult` / `CollectParam` / `CollectResult`；**收缩后 `CollectParam` / `CollectResult` 已删**（回收移出）。校验在 Service 用 `ApiAssert`，不用 `jakarta.validation`
- **`WorkOrderAnalysisService`**（构造器注入，`AgentStudioClient` 在构造器内创建，`@DS("ai")` 只标历史、本类已不直接写库）：
  - `submit`（现行口径）：参数校验（`startTime` / `endTime` 非空且 `start < end`）→ 取数 → 工单数 = 0 拒绝（**上限已移除**）→ 逐单渲染 Markdown 并流式上传（`ByteArrayInputStream` try-with-resources，MIME `text/markdown`）→ 全部上传完毕后**批量轮询** `retrieve`（6 轮 × 1s，任一被拒即抛错）→ 经 `AgentAppInvoker.invoke(appCode, request)` 建会话 + 发指令 → 校验返回 `extra.sessionId` → 返回 `sessionId` / `traceId` / `workOrderIds`
  - `resources`（现行口径）：**只挂工单文件** `{type: file, file_id, mount_path}`；首版的首项 `memory_library` 已移除
  - 调用轨迹：由 `agent` 侧审计链路（`AgentInvokeLogHook` 经 `AgentAppInvoker`）落库，**投递成功即 `SUCCESS` + `finish_reason = accepted`**；首版的「直插 `RUNNING` 行 + `payload` 契约 + `metadata.trace_id`」已移除
  - `collect`：**已随回收一并删除**（首版按主键取行 → `SessionStatusSnapshot.from` 取最后一个 `session_status` → 四路映射 → 归档 → 回填终态；`error_msg` 超 2000 截断；归档失败只记 warn）
  - 提交任一步失败异常透传；会话已建、Agent 已跑但调用未成功时不返回会话 ID
  - **SDK 调用收敛到 `protected` 方法**（现行只剩 `uploadWorkOrderFiles` 与 `waitUntilAvailable`；首版的 `createSession` / `sendInstruction` 已移入 `agent.llm.agentapp.DashscopeAgentStudioSessionClient`），单测用 `spy()` 覆盖，不触碰真实百炼。这不是封装层，只为可测
- **`WorkOrderAnalysisController`**：只有 `POST /work-order/managed-analysis/submit`，`@Log(operation = EXECUTE)`；`/collect` 已删
- **Modulith 边界修订（首版）**：`analysis.workorder` 直写审计表被 `ModulithTest` 拦（`agent` 模块 `allowedDependencies = {core, config}`，`audit` 原只发布查询面 `audit.query`）。**收缩后该路径已不存在**——审计改由 `agent` 侧自身的 Hook 落库，`analysis.workorder` 不碰 `audit`。首版为打通而新增的 `audit.write` 发布口已随之删除
- **`ApiAssert.fail(code, msg)`**：首版为第三方异常包装新增。**收缩后仍保留**（`ApiAssert` 现行仍有 `fail(IErrorCode)` / `fail(IErrorCode, String)` 两个无条件失败方法）
- **SDK 事实修正（首版回收用，收缩后归 05）**：`Message.getStopReason()` 只对 `session_status` 事件解析 `data.stop_reason`；终态判定必须同时看 `data.session_status`（`running` 的 `session_status` 事件 `stop_reason` 为空）
- **架构守护现状**：`AnalysisArchTest.dashscope_should_only_be_used_by_llm_package` 基线即挂 43 处（`dashscope.app..` 存量），规则**不覆盖** `agentstudio..`，本域不构成违规；`business_domains_should_not_depend_on_each_other`（stuckpoint → customerprofile）与 `ArchitectureTest.controller_must_not_*_mapper` 均为存量。按用户要求流程走通后再统一处理，本工单不豁免不修复
- **收口修订（2026-12-21）**：
  - ~~落库失败（`save` 返回 `false`）改为抛 `OPERATION_FAILED`~~（随直插审计表一并移除）
  - 错误码分层：入参校验 `PARAM_ERROR`；平台 / 投递失败 `OPERATION_FAILED`（原为 `BAD_REQUEST`，语义不准）
  - 上传不捕获异常：SDK 对 HTTP 失败抛 `com.alibaba.dashscope.exception.ApiException`（带平台 `statusCode` / `message`），原 `catch (Exception)` → `BAD_REQUEST` 会吞掉状态码；改为只对「成功但无文件 id」防御，`AgentStudioFile` 本身无成功标志
  - 静态常量只保留被 2 处以上引用的，单次引用内联到调用处
  - IDE 格式化整理：类 Javadoc 折行、常量与字段间空行
- **单测**：首版 19 个用例覆盖提交 + 回收；**收缩后工单域共 28 条**——`WorkOrderAnalysisServiceTest` 7 条（参数校验、工单数 0、不设上限全量通过、成功返回 `sessionId`/`traceId`/工单 ID、请求组装含 `resources` 与指令、平台异常透传、缺 `sessionId` 报 `OPERATION_FAILED`）、`WorkOrderInputQueryServiceTest` 8 条、`WorkOrderMarkdownAssemblerTest` 13 条（含预览打印）。回收相关用例随回收一并删除，恢复见 05

## 决策溯源

- Q3：验收口径——提交返回 `sessionId`；**回收拿文本与归档已收缩到 05**
- Q10：不做重复提交幂等
- Q11：终态四路映射（**已随回收收缩到 05**）
- Q13：路径前缀 `/work-order/managed-analysis`
- Q16：工单数 = 0 拒绝；**> 7 拒绝已收缩到 05**
- Q18：~~`agent_id` / `environment_id` 进 `yml`，复用 `memory-library-id`~~ → 实现修订：Agent / 环境读应用级参数；记忆库挂载收缩到 05
- Q23：走网关统一鉴权
- Q24 / Q25：改用 SDK、流式上传不落盘
- 评审修订（2026-12-21 第三次）：**不做任何封装**，SDK 直接嵌入业务代码；架构守护问题不在本版本处理
- 收缩修订（2026-12-22，代码）：回收接口 / 记忆库挂载 / 单批上限移出；改经 `AgentAppInvoker` 投递，日志由 agent 侧审计链路落库
- 回退（2026-12-23）：`payload` 扩列取消——实体字段与 DDL 列删除，审计表保持原结构，域内入参不落库
- 文档回写（2026-12-23）：本工单对齐已合入代码；待恢复三项（回收 / 记忆库 / 单批上限）登记为 05
- ~~实现修订（2026-12-21）：Modulith 边界冲突 → 在 `agent.audit` 新增写入面 `audit.write`~~ **首版方案，随直插审计表一并回退**（审计改由 agent 侧 Hook 落库）；SDK 调用收敛到 `protected` 方法仅为可测，不构成封装层
- spec D4、D5、D6、D7、D8、D9（2026-12-23 回写为收缩后口径）

## SDK 事实（已核实，`dashscope-sdk-java 2.22.29`，工作台已依赖）

- `AgentStudioClient.builder().apiKey(..).workspace(..).region(..).build()`；客户端每次调用新建，不复用
- `client.files().upload(filename, InputStream, mimeType)` 流式上传；`client.files().retrieve(fileId)` 取状态（`checking / available / rejected / type_rejected`）
- `client.sessions().create(SessionCreateParam)`：`agent`、`environmentId`、`title`、`resources`（`List<Map<String, Object>>`）
- `client.sessions().send(sessionId, List<JsonObject>)`：现行只发第一条用户消息（`ClientEvents.userMessage`），要求用户角色、非空纯文本
- ~~`client.sessions().events().list(...)` 返回 `CursorPage<Message>`，`getNextPage()` 非空继续翻页~~、~~`client.sessions().archive(sessionId)`~~、~~`Message.getStopReason()` 取停止原因~~、~~会话状态 `IDLE / RUNNING / RESCHEDULING / TERMINATED`~~：**回收相关，收缩时移出**（恢复见 05）
- **SDK 只在失败时关 `InputStream`，成功时不关**，调用方必须 try-with-resources

## 范围

**配置**：~~`ehub.ai-workbench` 下新增 `managed-agent-id`、`managed-environment-id`~~ **（实现修订）** 不新增 yml 条目；Agent / 环境读应用级参数（`extra.agentId` / `environmentId`），`apiKey` / `workspace` / `region` 在 yml。记忆库标识收缩后不再使用（恢复见 05）。

**提交接口** `POST /work-order/managed-analysis/submit`（现行口径）：
- 入参 `{startTime, endTime}`，校验 `startTime` / `endTime` 非空且 `start < end`
- 取数 → 工单数 = 0 抛参数错误「时间窗内无已办结工单」（**不设上限**）
- 每个工单组装 Markdown，文件名 `work_order_{task_id}.md`
- SDK 流程（写在 Service 的 `protected` 方法里）：
  1. 逐文件 `uploadWorkOrderFiles`（`ByteArrayInputStream` 包 UTF-8 字节，MIME `text/markdown`）
  2. 全部上传后 `waitUntilAvailable` 批量轮询（6 轮 × 1s）：每轮检索尚未 `available` 的文件，已可用的移出；任一被拒立即抛错，超时抛错
  3. 经 `AgentAppInvoker.invoke(appCode, request)` 建会话 + 发指令；`request.messages` 只放一条用户指令，`extra` 含 `title` 与 `resources`（**只挂文件**）
  4. 校验返回 `extra.sessionId` 非空，否则 `OPERATION_FAILED`
- 调用轨迹：由 `agent` 侧审计链路落库（投递成功即 `SUCCESS` + `finish_reason = accepted`）；工单域**不直插审计表**、不写任何扩展列
- 返回 `{sessionId, traceId, workOrderIds}`（首版的 `taskId` / `workOrderCount` 已移除）
- 平台调用异常（`AgentAppInvokeException` 包装）原样透传

**指令模板**（Service 常量）：列出 N 个文件的沙箱路径 `/mnt/session/uploads/work_orders/work_order_{task_id}.md` 及工单 ID 与类型名，要求逐单分析、在回复中直接给出结论、不要只写文件。

**回收接口**：**已删除**（2026-12-22 收缩）。终态改为经 `agent.agentsession` 的三个只读回看接口按会话 ID 实时透传平台 JSON（`GET /setting/agent/bailian/session`、`/session/events`、`/files`），后端不判定终态、不落库。首版口径（`POST /collect`，四路终态映射 → 归档 → 回填 `outcome` / `response_json` / `cost_ms` / token）恢复见 **05**。

## 约束

- **不做封装**：不建 `agent.managed` 包、不建 `ManagedAgentClient` 接口；SDK 对象在 `WorkOrderAnalysisService` 构造器里创建，调用写在 `protected` 方法里（会话创建 / 发消息的封装在 `agent.llm.agentapp` 适配器内，属既有 `AgentAppClient` 实现）
- 只用流式上传重载，`InputStream` 用 try-with-resources
- Controller 走网关统一鉴权；Controller → Service → Mapper 分层
- 参数校验走 `ApiAssert`
- `WorkOrderAnalysisService` 不叫 `QueryService`
- 构造器注入
- 工单域 `package-info.java` 写明「SDK 直接调用，流程验证阶段，封装待定」（现行描述已对齐「经 `AgentAppInvoker` 投递、日志由 agent 侧写入」）
- **架构守护不在本版本处理**：`AnalysisArchTest` 的「dashscope SDK 仅限 llm 包」规则会拦，跑通后再决定豁免或收敛，不在本工单修

## Acceptance criteria

> 勾选项为**当前代码**口径。首版标 `[x]` 但随回收一并删除的单测（`collect*` 系列）已改标并注明。未勾选项均为需真实凭证实跑的验收，不阻塞代码完成态；跑通后勾选。

**待验收（真实凭证，需实跑后勾选）**
- [ ] （待真实凭证）调提交接口（时间窗内有 1–3 单）→ 返回 `sessionId / traceId / workOrderIds`，百炼控制台能看到对应会话及挂载的文件
- [ ] （待真实凭证）调用轨迹行：`app_code = work_order_analysis`、`outcome = SUCCESS`、`finish_reason = accepted`（投递语义）
- [ ] （待真实凭证）`response_json.extra.sessionId` 为平台会话 ID，与提交返回的 `sessionId` 一致
- [ ] （待真实凭证）挂载的工单文件含物流信息板块（国内 + 国际，内容由用户实现时补入）
- [ ] （待真实凭证）现有审计页 `/setting/agent/audit` 按 `app_code = work_order_analysis` 能查到本次投递
- [ ] （待真实凭证）回看接口（`agent.agentsession`）按 `sessionId` 能取到会话与事件流

**提交单测（`WorkOrderAnalysisServiceTest`，7/7 通过）**
- [x] 入参为空 / 时间为空 / 起止倒置 → `PARAM_ERROR`，不取数、不调 Agent（`submitRejectsInvalidParams`）
- [x] 工单数 0 → 参数错误「时间窗内无已办结工单」，不上传、不调 Agent（`submitRejectsEmptyWindow`）
- [x] 工单数任意（不设上限）→ 全部通过并返回（`submitAcceptsAnyBatchSize`）
- [x] 成功 → 返回 `sessionId` / `traceId` / 工单 ID 列表（`submitReturnsSessionAndTrace`）
- [x] 以 `app_code = work_order_analysis` 调 Agent；`request.extra` 携带 `title` 与文件资源，`messages` 为指令（`submitBuildsRequestForRouter`）
- [x] 平台调用失败 → `AgentAppInvokeException` 透传（`submitFailsWhenPlatformFails`）
- [x] 平台返回不带 `sessionId` → `OPERATION_FAILED`（`submitFailsWhenSessionIdMissing`）

~~**参数校验（首版）**~~
- ~~工单数 8 → 参数错误（`submitRejectsTooManyWorkOrders`）~~ **已删除**：单批上限收缩移除（恢复见 05）
- ~~`entityId` 为空 / 空白 → 参数错误~~ **已删除**：记忆库挂载收缩移除，入参不再有 `entityId`
- ~~回收不存在的 `taskId` → 参数错误（`collectRejectsInvalidTask`）~~ **已删除**：回收接口移除（恢复见 05）

~~**回收单测（首版，随回收一并删除）**~~
- ~~回收时 Agent 仍在运行 → 返回 `RUNNING`，行未变（`collectKeepsRunningWhenInFlight`）~~ **已删除**
- ~~回收已 `SUCCESS` → 直接返回，不重复归档（`collectShortCircuitsOnTerminalRow`）~~ **已删除**
- ~~`requires_action` → `ERROR`（`collectErrorsOnRequiresAction`）~~、~~`terminated` → `ERROR`（`collectErrorsOnTerminated`）~~、~~`error_msg` 超 2000 截断（`errorMsgIsTruncated`）~~ **已删除**（恢复见 05）

**待验收·失败路径（真实凭证）**
- [ ] （待真实凭证）`submit` 中途抛异常（如 SDK 鉴权失败）→ 异常透传，不返回 `sessionId`
- [ ] （待真实凭证）现有同步调用（`AgentInvokeLogHook` 路径）行为不变
