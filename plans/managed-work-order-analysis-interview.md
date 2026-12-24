# 托管工单分析 — 访谈记录

特性：`managed-work-order-analysis`
日期：2026-12-21
状态：已定稿（4 轮，Q1–Q23，全部按推荐答案落定）

> 编号一经写出永不重排。PRD 以 `Qn` 引用本文件作为决策溯源。

## 预访谈已定决策（PRD 流程前的对话，按时间顺序编号 P1–P8）

| 编号 | 决策 | 用户原话摘要 |
|---|---|---|
| P1 | 用百炼托管 Agent 托管分析；本地定时任务 / 手动接口触发，组织文本后发到 Agent | 「百炼的 managed agent 用于托管 agent 运行……将文本信息组织好之后发送到 agent」 |
| P2 | 挂载的是 `memory_library`（百炼记忆库），不是 `memory_store` | 「挂载的是 memory_library」 |
| P3 | 一个工单一个文件，统一挂载到会话 | 「我会将近期所有的工单拆成一个一个文件」 |
| P4 | 不需要实时输出，事后获取会话或文件形式的输出即可 | 「这是一个长任务，我只需要过后能获取会话或文件形式的输出」 |
| P5 | `entity_id` 手动填写 | 「entity_id 手动填写」 |
| P6 | 分析完成后归档会话 | 「归档」 |
| P7 | 不做长任务抽象，只做这一个场景；配置写死；回收手动触发 | 「暂时不要做长任务抽象……先设定为代码写死……回收暂时使用手动触发」 |
| P8 | 本版本目的是打通任务流程，配置与自动化不在验收标准中 | 「对于配置、自动化不做要求，不在本次开发的验收标准中」 |

## 第一轮：PRD 定位与验收边界

### Q1 - PRD 与现有 spec 的关系

**问题**：`.scratch/memory-management/spec.md` 是 9953/9954/9955 三条 TAPD 需求的拆解（`needs-info`）。本次「托管分析域 + 工单分析」是 9955「记忆自动抽取」的实现载体之一。PRD 怎么定位？

- A. 独立 PRD，与 spec 平行
- B. 作为 spec 的子需求，PRD 标题明确挂 9955
- C. 先不管 spec，只写流程打通的 PRD

**推荐**：B。spec 阻塞项 3「9955 事件源」本轮已有答案（定时扫审批任务），阻塞项 1/2 也有实测结论；挂 9955 保留溯源，又能回头补齐 spec 的 `needs-info`。

**用户答案**：B（按推荐）。

### Q2 - 特性命名

**问题**：`plans/<feature-name>-prd.md` 的 `<feature-name>` 用什么？

- A. `managed-work-order-analysis`
- B. `work-order-memory-extract`
- C. 其它

**推荐**：A。描述「做什么」（托管方式跑工单分析），记忆抽取是 Agent 内部的事。

**用户答案**：A（按推荐）。

### Q3 - 本版本验收口径

**问题**：以下哪些算本版本验收项？

- A. 提交接口返回 `sessionId`，回收接口能拿到 Agent 回复文本
- B. 回收后自动归档会话
- C. 分析结果落库可查
- D. `entity_id` / `agent_id` / `memory_store_id` 全部写死，接口不暴露
- E. 定时触发

**推荐**：A + B + C + D，E 不算。D 中 `entity_id` 仍作为接口入参（见 P5），`agent_id` / `memory_store_id` 写死。

**用户答案**：A + B + C + D，E 不算；`entity_id` 为接口入参（按推荐）。

### Q4 - 回收接口的粒度

**问题**：回收按「一次提交」（一个 `sessionId`）还是按单个工单？

**推荐**：按提交批次。一次提交 = 一个会话 = 一个分析结果。

**用户答案**：按提交批次（按推荐）。

### Q5 - Agent 输出形态

**问题**：回收时拿到的「分析文本」是什么？

- A. Agent 最终回复消息（`assistant` 角色的 `message` 事件文本）
- B. Agent 写到 `/mnt/session/outputs/` 的产物文件
- C. 两者都要

**推荐**：A。本版本只打通流程；产物文件下载留到下一版。Agent 提示词要让它在回复里给结论。

**用户答案**：A（按推荐）。

### Q6 - 失败处理

**问题**：提交或回收失败（上传被拒、会话创建失败、`requires_action`、超时未终态）怎么处理？

- A. 只记 `FAILED` + 错误信息，不重试、不告警
- B. 加告警
- C. 加自动重试

**推荐**：A。`requires_action` 归为 `FAILED` 并记录 `stop_reason`。

**用户答案**：A（按推荐）。

## 第二轮：取数口径与状态落库

### Q7 - 取数口径

**问题**：`work-order-query.md` 留有 5 个待确认项。本版本取数：

- A. 完全按该文件，待确认项按现状假设走
- B. 先确认 5 项再写 PRD
- C. 砍掉不确定的部分（包裹拦截跨库、处理人），只做工单 + 订单商品 + 留言

**推荐**：C。`customer_100.return_order` 跨库，工作台无此数据源；`opt_type = 1` 与留言截断按现状假设。取数收敛为 **tenant 单库 7 张表**。

**用户答案**：C（按推荐）。

### Q8 - 工单文件内容格式

**问题**：一个工单一个 `.md` 文件，内容结构是什么？

- A. Markdown：工单基本信息 + 表单项 + 消息 + 订单商品 + 留言，每板块一个二级标题
- B. JSON 原样导出
- C. 按 Agent 提示词要求来

**推荐**：A。文件名 `work_order_{task_id}.md`，开头带工单 ID 和类型。

**用户答案**：A（按推荐）。

### Q9 - 任务状态表设计

**问题**：批次表字段：主键、`session_id`、`entity_id`、时间窗、工单数、状态、失败原因、结果文本、时间戳。工单明细要不要落表？

- A. 只落批次表，工单 ID 列表存 JSON
- B. 批次表 + 明细表
- C. 只落批次表，不记工单明细

**推荐**：A。结果文本用 `MEDIUMTEXT`。

**用户答案**：A（按推荐）。

### Q10 - 重复提交的幂等

**问题**：同时间窗 + 同 `entity_id` 重复提交怎么办？

- A. 不做幂等，每次新建会话
- B. 已有 `SUBMITTED` 时拒绝
- C. 任何状态都拒绝

**推荐**：A。手动测试阶段，幂等妨碍重跑。

**用户答案**：A（按推荐）。

### Q11 - 回收时的终态判定

**问题**：回收接口拉事件列表后如何映射？

- A. `end_turn` → `DONE` + 落结果 + 归档；`requires_action` → `FAILED`（不归档）；`terminated` → `FAILED`；`running` → 保持 `SUBMITTED`
- B. `requires_action` → 保持 `SUBMITTED`

**推荐**：A。本版本无人工回填接口，`requires_action` 直接判失败；失败不归档以保留事件。

**用户答案**：A（按推荐）。

### Q12 - 文件可用等待

**问题**：上传后 `status` 从 `checking` 到 `available` 才能挂载。提交接口：

- A. 同步轮询（上限 60 秒），全部就绪后建会话
- B. 异步，后台等就绪再建会话

**推荐**：A。工单少，串行可接受；异步会多一个状态。

**用户答案**：A（按推荐）。

## 第三轮：接口、指令与架构落点

### Q13 - 接口路径与风格

**问题**：两个接口的路径前缀用 `/analysis/work-order` 还是业务语义前缀？

**推荐**：`/work-order/managed-analysis`。现有域前缀都是业务语义，不带模块名。

**用户答案**：按推荐。

### Q14 - 发送给 Agent 的指令文本

**问题**：驱动 Agent 的 `message` 事件内容来源？

- A. 代码写死固定模板（文件清单 + 逐单分析要求）
- B. 从 `ai_agent_setting` 读
- C. 接口入参

**推荐**：A。分析维度由 Agent 自身系统提示词定义，调规则不改代码。

**用户答案**：A（按推荐）。

### Q15 - 挂载路径与文件命名

**问题**：挂载路径用目录隔离还是平铺？

- A. `/uploads/work_orders/work_order_{task_id}.md`
- B. `/uploads/work_order_{task_id}.md`

**推荐**：A。

**用户答案**：A（按推荐）。

### Q16 - 会话资源上限的兜底

**问题**：每会话最多 8 项资源（含 1 个 `memory_library`），一批最多 7 个工单文件。超出怎么办？

- A. 校验工单数 ≤ 7，超出拒绝（`PARAM_ERROR`）
- B. 自动分批多会话
- C. 合并文件绕过

**推荐**：A。分批会让状态机变成二级结构。**与 Q8「一单一文件」强绑定**：若 7 单上限对测试不够，Q8 要改回合并文件。

**用户答案**：A（按推荐），接受 7 单上限。

### Q17 - 新增代码的架构落点

**问题**：落点：`agent.external.session` / `agent.external.file`（新包）、`BailianApiExecutor` 扩展 multipart、托管 Agent 调用入口、`analysis.workorder`（新包）、`external.tenant` 补审批表只读实体。调用入口放 `agent.runtime` 还是新开 `agent.managed`？

**推荐**：新开 `agent.managed`。`runtime` 是同步调用编排且有 ArchUnit 规则约束；托管 Agent 是另一套协议。

**用户答案**：按推荐，新开 `agent.managed`。

### Q18 - 写死配置的值来源

**问题**：`agent_id`、`environment_id`、`memory_store_id` 放哪？

- A. 常量类
- B. `application.yml` 配置项（`WorkbenchProperties` 加字段）

**推荐**：B。常量意味着换 Agent 要发版；`yml` 可改配置重启。复用已有 `memoryLibraryId`，新增 `managedAgentId`、`managedEnvironmentId`。

**用户答案**：B（按推荐）。

## 第四轮：测试与边角

### Q19 - 测试范围

**问题**：本版本要测什么？

- A. 契约序列化测试
- B. `BailianApiExecutor` multipart 测试
- C. 终态判定测试
- D. 工单文本组装测试
- E. 真实 API 冒烟测试

**推荐**：A + B + C + D，E 可选（默认禁用，打通时手动跑）。

**用户答案**：A + B + C + D，E 可选（按推荐）。

### Q20 - 取数分批的 `IN` 列表大小

**问题**：`IN` 按 500~1000 分批还是全量？

- A. 不分批（最多 7 个 ID）
- B. 按文档分批

**推荐**：A。

**用户答案**：A（按推荐）。

### Q21 - `package-info` 与架构文档更新

**问题**：四个新包的 `package-info.java` 与父包文档更新算交付物吗？

**推荐**：算。工作台硬性约定，`ModulithTest` 会校验。

**用户答案**：算（按推荐）。

### Q22 - DDL 放哪

**问题**：批次状态表建表语句放哪？

- A. 新建 `docs/sql/ai_work_order_analysis_task.sql`
- B. 合并到现有文件

**推荐**：A。一表一文件。

**用户答案**：A（按推荐）。

### Q23 - 接口鉴权

**问题**：两个接口要不要加角色限制？

- A. 与现有 Controller 一致，走网关统一鉴权
- B. 加角色限制

**推荐**：A。分级权限属 9954 管理侧，不在本版本。

**用户答案**：A（按推荐）。

## 评审修订（2026-12-21，spec 与工单评审阶段）

### Q24 - 托管 Agent 接入方式：手写 HTTP 契约 vs 官方 SDK

**问题**：spec 初版按手写 HTTP 契约设计（工单 01 给 `BailianApiExecutor` 加 multipart，工单 02 手写会话 / 文件契约）。用户指出「百炼的文件上传是有 SDK 的」。核实事实：工作台已依赖的 `dashscope-sdk-java 2.22.29` 含 `com.alibaba.dashscope.agentstudio` 包，覆盖 `AgentStudioClient` / `Files` / `Sessions` / `SessionEvents` 全部操作，自动解析基地址与鉴权。

- A. 维持手写 HTTP 契约
- B. 改用 SDK，删掉 multipart 扩展与手写契约，`ManagedAgentClient` 直接调 SDK
- C. 改用 SDK 但再做一层薄封装

**推荐**：B。SDK 本身就是封装层，再包一层只是重复间接。工单由 7 张精简为 5 张。

**用户答案**：B（接受推荐）。

**事实补充**：SDK 有 `RESCHEDULING` 会话状态（HTTP 文档未提及），回收判定按进行中处理。

**对前序决策的影响**：Q19 的 A（契约序列化）与 B（multipart 上传）两项随本决策作废，测试范围改为「托管 Agent 调用入口 / 工单文本组装 / 编排」三类。

### Q25 - 文件上传不落本地文件

**问题**：SDK 的 `Files.upload` 有两个重载——读本地文件路径 / 读 `InputStream`。用户问「我们不会生成本地文件怎么办」。

- A. 先把 Markdown 写到临时文件再上传
- B. 用流式重载 `upload(filename, InputStream, mimeType)`，`ByteArrayInputStream` 包内存字节

**推荐**：B。不落盘、不产生临时文件。

**用户答案**：B（接受推荐，顺带确认原 multipart 工单「完全没用了」）。

### Q26 - 封装时机：先封装 vs 先跑通

**问题**：基于 SDK 签名设计了 `ManagedAgentClient` 接口 + `SdkManagedAgentClient` 实现 + 自有命令 / 结果 / 事件类型（mock 边界在接口上）。用户指出：「目前去设计 ManagedAgentClient 有些太早，我们还不确定哪些能力需要封装、最终使用流程也未确定，先用 executor 把流程走通之后再考虑封装」，随后进一步明确「连这个封装都不要了，直接嵌入到业务代码中去」，并说明「当前不是最终验收版本，这些架构问题都不是问题」。

- A. 接口 + 实现 + 自有类型，mock 边界在接口上
- B. 一个 executor 类直接调 SDK，不建接口
- C. 不建任何类 / 包，SDK 直接在业务 Service 内调用

**推荐**：（初稿推荐 A，被用户否决）。

**用户答案**：**C**。

**后果与用户确认**：
- 工单由 5 张减为 4 张，原「`ManagedAgentClient`」工单删除，SDK 调用并入「提交与回收接口」工单
- `AnalysisArchTest` 的「dashscope SDK 仅限 `aiinfra.llm` 包」规则会拦住工单域——**不在本版本处理**，`package-info` 登记例外即可
- 本版本不做单元测试（SDK 类是 `final`，嵌入后无 mock 边界），验收以真实凭证跑通全链路为准
- 以上架构问题留给封装阶段

### Q27 - 取数范围增补物流信息

**问题**：用户在工单评审时提出：取数要包含订单的物流信息（国内 + 国际），`work-order-query.md` 原本没有定义；这些在实现过程中由用户自己处理。

**决策**（用户直接给出，无推荐项）：
- 物流信息（国内 + 国际）**属本版本取数范围**
- 表、关联键、字段**不在 spec / 工单 / `work-order-query.md` 中定义**，由用户在实现时确定并补入 `work-order-query.md` 第 7 节
- 工单 01 只要求取数模型为国内 / 国际物流预留挂载位置；工单 02 的 Markdown 骨架固定「物流信息」板块位置（订单留言之后）与两个三级标题，内容由用户实现时补

**对前序决策的影响**：Q7「取数收敛为 tenant 单库 7 张表」增补为「7 张表 + 物流信息（口径待定）」；Q8 的 Markdown 板块由六个增为七个。

### Q28 - 表字段精简与 payload

**问题**：用户指出 `work_order_ids`、`work_order_count` 没有必要存在，直接用 `payload` 承载即可，并要求不用 `JSON` 类型、全用 `TEXT`（这些字段明确不会参与查询）。

**决策**（用户直接给出）：
- 增加 `payload TEXT`，承载会话挂载资源等额外属性
- `work_order_ids` 改 `TEXT`，不用 `JSON` 类型
- 随后进一步：`work_order_ids` / `work_order_count` 删除，全部进 `payload`

**用户答案**：接受，按用户要求执行。

### Q29 - 表改为托管任务执行日志

**问题**：用户要求把表设计成**托管任务的执行日志表**，参考 `ai_agent_invoke_log` 的结构（一次执行一行、终态回填、`started_at` / `finished_at` 两列时间）。

**决策**（用户直接给出）：
- 表名 `ai_work_order_analysis_task` → `ai_managed_task_log`，通用化
- 工单专属列（`entity_id` / `window_*` / `work_order_count` / `work_order_ids`）全部删除，由 `task_type` + `payload` 承载
- 结构对齐 `ai_agent_invoke_log`：`outcome` / `cost_ms` / `finish_reason` / `error_msg` / `input_token` / `output_token` / `started_at` / `finished_at`
- 唯一键 `session_id`，终态按 `session_id` 回填
- 实体与 Mapper 放 `aiinfra`（表跨域通用）

**与 Q26 的关系**：不矛盾。Q26 否的是代码层封装（接口 / 包 / 事件模型）；本决策是表层面通用化，`task_type` 是字符串列，不是代码抽象。

**用户答案**：按用户要求执行。

### Q30 - 不新建表，复用 `ai_agent_invoke_log` + 扩 `payload`

**问题**：用户翻阅 Session 调用 API 后认为，托管任务的执行日志可以直接存 `ai_agent_invoke_log`，只需扩一个 `payload` 字段，不必新建表。

**决策**（用户直接给出）：
- 删除 Q29 新建的 `ai_managed_task_log`（DDL 已删）
- `ai_agent_invoke_log` 加 `payload TEXT NULL`，实体 `AiAgentInvokeLog` 同步加字段
- 字段映射：`trace_id` 存会话 ID；`app_code = WORK_ORDER_ANALYSIS`、`app_kind = BAILIAN`、`is_stream = 0`；`outcome` 复用现有枚举（`RUNNING / SUCCESS / ERROR`，不扩）；回复文本存 `response_json`
- 工单域直接 insert / update，不经 `AgentInvokeHook`

**推翻**：Q29 的「新建通用执行日志表」。

**用户答案**：按用户要求执行。

**r2 修订（同日）**：用户指出 `trace_id` 不存会话 ID——Session 调用有 `metadata` 字段，请求中设置、响应原样返回。改为：`trace_id` 保持原语义（工作台生成的链路 ID），创建会话时 `metadata.trace_id = traceId` 透传到平台，会话 ID 存 `payload.sessionId`。SDK 事实：`SessionCreateParam.metadata` 为 `Map<String, String>`，`Session.metadata` / `Message.metadata` 原样返回。

**回退（2026-12-23，用户决定）**：删除 `AiAgentInvokeLog` 的 `payload` 扩展——实体字段与 DDL 列一并移除，审计表保持原结构，域内入参不落库；工单域 `payload` 契约不再列入工单 05 的恢复范围。Q30 的「不新建表、复用 `ai_agent_invoke_log`」仍然成立，仅「扩 `payload` 列」作废。
