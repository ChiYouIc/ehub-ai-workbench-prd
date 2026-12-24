PRD: 托管工单分析（managed-work-order-analysis）
版本: v1.5（2026-12-23 收缩定稿：提交—投递打通为准，回收 / 记忆库挂载 / 单批上限 移入后续工单 05；对齐已合入代码。审计表不引入域内入参列）
日期: 2026-12-23
状态: final
母本: TAPD [9955 记忆自动抽取与分类写入](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009955)，父需求 [9948](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009948)
上游需求拆解: [`.scratch/memory-management/spec.md`](../.scratch/memory-management/spec.md)，状态 `needs-info`
取数口径: [`.scratch/managed-work-order-analysis/work-order-query.md`](../.scratch/managed-work-order-analysis/work-order-query.md)
访谈记录: [`managed-work-order-analysis-interview.md`](./managed-work-order-analysis-interview.md)（Q1–Q23 + 预访谈 P1–P8）
配套 spec: [`.scratch/managed-work-order-analysis/spec.md`](../.scratch/managed-work-order-analysis/spec.md)

---

## Problem Statement

「一人一分身」要求每个采购系统账号有一份百炼记忆空间，作为个人 Agent 的数据底座。记忆的来源是采购员处理过的工单：物流赔偿、物流查询、商品补发、退款申请四类售后审批任务办结后，其表单项、处理消息、关联采购订单的商品与留言，承载了「这类问题当时是怎么处理的」。

这些工单目前只躺在采购系统的审批表和订单表里，没有任何链路把它们变成可复用的记忆。运营要沉淀经验只能人工翻表、手工整理，效率低且口径不统一。记忆空间的写入侧（9955）因此缺少一个可运行的最小闭环：**从工单到记忆**这一段没有打通。

同时，工作台现有的分析骨架是同步单轮语义（调用 → 立即拿结果 → 落库），而百炼托管 Agent 的分析是长任务（提交后在平台侧异步运行数分钟），两者不匹配。要接入托管 Agent，需要一条独立的「提交—投递」流程。

## Solution

在工作台新建**托管工单分析域**，用百炼托管 Agent 跑长任务分析：

1. 运营通过接口指定时间窗，提交一批已办结的售后审批工单。
2. 工作台从 tenant 库按工单维度取数（单表 `IN` 批量查，不做多表 JOIN），每个工单组织成一个 Markdown 文件。
3. 文件流式上传到百炼工作空间，全部上传完毕后批量轮询到 `available`，再经统一调用入口建会话、发指令；提交立即返回会话 ID 与调用链路 ID。
4. 提交返回 `sessionId` 与 `traceId`；调用轨迹落 `ai_agent_invoke_log`（由 `agent` 侧审计链路统一写入）。
5. 本版本**不做回收**：终态由独立回看接口（`agent.agentsession`）按会话 ID 实时透传平台事件，供人工在 Agent 日志详情查看。

本版本目标是**把提交这段流程打通**。配置项写在 `yml`，不做定时触发、不做重试告警、不做长任务抽象。

## User Stories

1. 作为运营，我想通过接口提交一个时间窗内的售后审批工单进行分析，以便把工单处理经验沉淀到指定账号的记忆空间。
2. 作为运营，我想提交接口立即返回会话 ID 与调用链路标识，以便不用等待长任务完成就能继续其它操作、并能回查这次调用。
3. 作为运营，我想提交时时间窗内没有工单会被明确告知，以便确认时间窗是否正确。
4. 作为运营，我想文件上传后等待可用的时间有上限，以便平台审核卡住时接口不会无限挂起。
5. 作为运营，我想文件上传被平台拒绝（如类型不允许）时任务直接失败并记录原因，以便排查是文件内容还是平台问题。
6. 作为运营，我想会话创建失败时不留下无意义的调用行，以便不留半成品状态。
7. 作为运营，我想同一时间窗可以重复提交，以便测试阶段能重跑同一批工单。
8. 作为运营，我想提交返回的工单 ID 列表与实际挂载的文件数一致，以便核对取数是否正确。
9. 作为运营，我想每个工单的取数内容有稳定的 Markdown 结构，以便 Agent 能可靠理解字段含义。
10. 作为运营，我想事后按会话 ID 回看平台事件，以便确认 Agent 是否跑完、拿到分析文本。
11. 作为开发，我想托管会话的创建与发消息经工作台统一调用入口（`AgentAppInvoker`），以便复用应用解析与调用审计。
12. 作为开发，我想新增的包都有 `package-info.java`，以便符合工作台的架构约定。
13. 作为开发，我想工单分析域不经过 `AnalysisExecutor`，以便不被同步单轮契约束缚。

## Implementation Decisions

### 架构落点（Q17，2026-12-23 收缩定稿）

本版本的实现口径以**已合入代码**为准：

- **`analysis.workorder`（新包）**：工单分析域，含 Controller / Service（取数 `WorkOrderInputQueryService`、渲染 `WorkOrderMarkdownAssembler`、提交编排 `WorkOrderAnalysisService`）/ vo。**百炼 SDK（`dashscope-sdk-java` 的 `agentstudio` 包）直接在 `WorkOrderAnalysisService` 内调用**，只用于文件上传与可用性轮询；建会话与发消息经统一入口。
- **`agent.llm.agentapp`（补现有）**：新增 `DashscopeAgentStudioSessionClient`（`AppKind.BAILIAN_MANAGED`），托管会话的创建、资源挂载与首条消息发送收敛在该适配器内，仍与同步 / 流式对话实现解耦。
- **`external.tenant`（补现有）**：补充订单物流镜像（`TenantOrdersLogistics` 等），审批四表实体与 Mapper 已存在，直接复用。
- **明确不在本版本处理**（留给后续，见工单 05）：回收接口与终态判定 / 会话归档；记忆库挂载（`memory_library` + `entity_id`）；单批工单数上限。
- **审计表不扩域内入参列**：`ai_agent_invoke_log` 保持原结构，不引入 `payload` 一类扩展列；会话 ID 存 `response_json.extra.sessionId`，域内入参（时间窗 / 工单 ID 列表）由提交入口即时解析，不额外落库。

### 取数口径（Q7、Q20、Q27）

按 [work-order-query.md](../.scratch/managed-work-order-analysis/work-order-query.md) 的「工单维度、单表 `IN` 批量查」原则，砍掉跨库的包裹拦截查询（`customer_100.return_order`，工作台无此数据源）与处理人维度。取数收敛为 tenant 单库 7 张表各查一次，外加订单物流（国内 + 国际）。

| 表 | 条件 | 用途 |
|---|---|---|
| 审批任务主表 | 时间窗 + 审批类型 + 状态 | 登记，取 `opt_id`（采购订单 ID） |
| 审批表单项值 | `task_id IN` | 表单填写值 |
| 审批表单项定义 | `id IN` | 字段名与类型 |
| 审批任务消息 | `task_id IN` | 处理过程消息 |
| 采购订单 | `id IN` | 订单基础信息 |
| 订单商品项 | `order_id IN` | 商品明细 |
| 订单留言 | `order_id IN` | 整单留言（`og_id = 0`）与商品项留言（按 `og_id` 拆两个板块） |
| **订单物流（国内 + 国际）** | 本工单实现 | 组装国内 / 国际两板块的物流记录与轨迹 |

工单筛选条件：`opt_type = 1`（采购订单）、`approval_id IN (46, 47, 48, 49)`、`status IN (3, 4)`、`upd_time` 落在时间窗（左闭右开）。`IN` 列表不分批——**本版本不设单批上限**（原 7 单上限随回收需求一并收缩）。

### 工单文件（Q8、Q15）

- 一个工单一个 Markdown 文件，文件名 `work_order_{task_id}.md`。
- 文件开头写工单 ID 与审批类型（46 物流赔偿 / 47 物流查询 / 48 商品补发 / 49 退款申请，代码内映射，不关联 `approval_base_info`）。
- 正文按板块组织，每个板块一个二级标题：工单基本信息、表单项、处理消息、采购订单、订单商品、订单留言、订单商品项留言、物流信息（下分「国内物流」「国际物流」两个三级标题，各一张九列横表，轨迹并入最后一列）。表格用 Markdown 表格。
- 挂载路径 `/uploads/work_orders/work_order_{task_id}.md`；沙箱内实际路径为 `/mnt/session` + 挂载路径，只读。
- 无数据板块写「无」，空值写「-」；发起人只输出 `user_id`，不输出姓名。

### 会话与指令（Q5、Q12、Q14、Q16）

- 挂载资源：**本版本只挂工单文件**（`{type: file, file_id, mount_path}`）。记忆库挂载（`{type: memory_library, memory_store_id, entity_id}`）收缩到工单 05。
- 文件上传后**批量轮询**：每轮检索全部尚未 `available` 的文件，已可用的移出待校验集合；任一文件被拒立即抛出；上限 6 轮、每轮间隔 1 秒（超时即失败）。
- 会话创建与首条消息发送经 `WorkOrderAnalysisService.submit` → `AgentAppInvoker.invoke(appCode, request)`。提交的 Agent 与运行环境从**应用级参数**读取（`extra.agentId` / `environmentId`），记忆库相关入参本版本不传。
- 返回的响应 `extra.sessionId` 为平台会话 ID；调用链路标识从 `AgentInvokeResult.traceId()` 取（与现有 `AgentInvocation.start()` 同口径）。
- 指令由固定模板生成：列出每个工单的沙箱路径、ID 与类型名，要求逐单分析并在回复中直接给出结论，不要只写入文件。分析维度与输出格式由 Agent 自身系统提示词定义，工作台不维护。

### 执行日志与状态（Q9、Q11，收缩定稿）

- **不新建表**。托管会话本质上是一次 Agent 调用，与 `ai_agent_invoke_log`「一次调用一行、`trace_id` 唯一、终态回填、token 计量」口径一致，只是生命周期从秒级变为分钟级。
- **写入口径**：调用轨迹由 `agent` 侧审计链路（`AgentInvokeLogHook` 经 `AgentAppInvoker`）落库；请求全文（含 `extra` 中的 Agent / 资源）存 `request_json`，响应（含 `extra.sessionId`）存 `response_json`。**投递成功即 `SUCCESS` + `finish_reason = accepted`**——审计行记录的是「投递」这一动作的终态，不是托管任务的终态。
- **托管任务终态本版本不回写**：平台侧运行状态经回看接口实时查询，不落到审计表，状态机（`RUNNING → SUCCESS / ERROR`）随之移入工单 05。
- `app_code = work_order_analysis`（`ai_agent_setting.app_code`），`app_kind = BAILIAN_MANAGED`。

### 接口（Q13、Q23）

| 接口 | 方法 | 路径 | 入参 | 出参 |
|---|---|---|---|---|
| 提交 | POST | `/work-order/managed-analysis/submit` | `startTime`、`endTime` | `sessionId`、`traceId`、`workOrderIds` |

- 网关前缀：与其它业务域一致（非 `open` 模块的 `analysis` 业务加网关前缀 `/api/ai`）；鉴权走网关统一鉴权，不加角色限制。
- 入参校验：`startTime` / `endTime` 非空且 `start < end`。
- **回收接口收缩**（原为 `POST /work-order/managed-analysis/collect`），终态回看由 `agent.agentsession` 的三个只读接口承担（`/setting/agent/bailian/session`、`/session/events`、`/files`）。

### 配置（Q18，实现修订）

`application.yml` 的 `ehub.ai-workbench` 下连接凭证（`api-key` / `workspace-id` / `region`）保留；Agent / 环境 / 记忆库**不进 yml**，由应用级参数传入。本版本不做配置热更新。

### 平台能力与 SDK 口径（2026-12-21 定稿，代码已核）

工作台使用 `dashscope-sdk-java` 的 `com.alibaba.dashscope.agentstudio` 包，SDK 官方封装，调用前**必须**核对其方法签名，不自行编写 HTTP 协议层。

- `AgentStudioClient(apiKey, workspace)` 自动解析端点 `https://{workspace}.{region}.maas.aliyuncs.com` 与 Bearer 鉴权；客户端每次调用新建，不复用。
- `files().upload(filename, InputStream, mimeType)` **流式上传**。不读本地文件；工单 Markdown 在内存中直接上传，不落盘；上传后 `status: checking → available` 才可挂载；`.md` 在扩展名白名单内。
- `files().retrieve(fileId)` 取文件状态（`checking / available / rejected`），本版本用批量轮询等待全部文件可用。
- `sessions().create(param)`：`resources` 为 `List<Map>`，文件元素 `{type: file, file_id, mount_path}`，`mount_path` 必须以 `/uploads/` 开头。
- `sessions().events().send(sessionId, events)`：发送用户消息（`ClientEvents.userMessage`）。
- 托管会话创建 / 发消息 / 事件查询在 `agent.llm.agentapp.DashscopeAgentStudioSessionClient` 内封装；会话事件与文件的**只读回看**契约在 `agent.external.agentsession`（纯 HTTP，不引 SDK）。

## Testing Decisions

**本版本单测覆盖不到 SDK**（2026-12-22 收缩后已补）：SDK 调用已收敛到 `WorkOrderAnalysisService` 的 `protected` 方法与 `agent.llm.agentapp` 适配器内，单测用 spy / mock 覆盖。

| 范围 | 验收方式 |
|---|---|
| 取数 | 真实 tenant 库，时间窗内有工单时能查到完整数据 |
| Markdown 组装 | 单测断言八个板块顺序、无数据写「无」、空值写「-」 |
| 提交编排 | 单测覆盖参数校验、工单数 0、请求组装（`resources` / 指令）、平台异常透传、缺 `sessionId` 报错 |
| 全链路 | 真实凭证：提交接口 → 返回 `sessionId` / `traceId` → 百炼控制台会话与挂载文件可见 → 回看接口取事件 |
| 失败路径 | 单测 + 接口调用触发，看返回与审计行 |

架构守护测试（`AnalysisArchTest` 的 dashscope 规则、`ArchitectureTest` 的存量违规）**不在本版本验收范围**。

## Out of Scope

- **回收接口与终态回写**（原 `collect`：终态判定、`outcome` 回填、会话归档、失败原因落库）→ 工单 05
- **记忆库挂载**（`memory_library` + `entity_id`）→ 工单 05
- **单批工单数上限**（原 7 单）→ 工单 05（若回收恢复则上限需一并恢复）
- 定时触发与自动回收（P7、Q3-E）
- 失败重试与告警（Q6）
- 重复提交幂等（Q10）
- 长任务抽象 / 通用托管任务骨架（P7）
- 跨库包裹拦截查询（`customer_100.return_order`）与处理人维度（Q7）
- Agent 产物文件（`/mnt/session/outputs/`）下载（Q5）
- 人工回填接口（`requires_action` 的处理）（Q11）
- 配置热更新、按账号灰度开关（P8）
- 接口角色限制与分级权限（Q23，属 9954 管理侧）
- 记忆条目的查看、干预、清理（属 9954）
- 账号与记忆空间的绑定关系管理（属 9953）

## Further Notes

### 对上游 spec 的影响

本 PRD 可部分回答 [spec.md](../.scratch/memory-management/spec.md) 第 7 节的阻塞项：

- **阻塞项 3（9955 事件源）**：本版本的实现是「按时间窗扫审批任务表」，`work-order-query.md` 记录了取数口径。spec 可据此从 `needs-info` 往前推。
- **阻塞项 1 / 2（程序化创建记忆空间 / 条目 API）**：调研发现「百炼记忆库（`memory_library`）」与「托管 Agent Memory Store」是两套不同的资源。托管 Agent Memory Store 有完整的创建 / 列出 / 条目 CRUD API（工作台 `agent.external.memorystore` 已有契约）；百炼记忆库的条目 API 归属需在 spec 中明确。本 PRD 只消费 `memory_library` 的挂载能力，不涉及创建。
- **阻塞项 6（`account_memo` 归属）**：本版本不传 `entity_id`（记忆库挂载已收缩）；正式版本必须回到 spec 统一口径。

### 已知假设与风险

- `opt_type = 1` 等于「采购订单」是按现状假设（`work-order-query.md` Q1），未经业务方确认。若假设错误，`opt_id` 关联 `orders.id` 会错配。
- 订单留言未按时间截断，任务办结后的留言会被带入（`work-order-query.md` Q4）。本版本按「沉淀经验」口径接受。
- 不设单批上限后，工单数过多会导致会话资源超限（平台每会话 8 项资源）或指令表格过长；收缩前为 7 单，恢复回收时需一并重新决策。
- 平台无会话级成本上限，超长分析的费用需靠时间窗控制。
- 审计行 `outcome = SUCCESS` 只代表投递成功，不代表托管任务完成；排查时须以回看接口 / 百炼控制台为准。

### 后续版本候选

- **工单 05**：回收接口与终态回写、记忆库挂载、单批上限（本版本已收缩的三项）
- 定时触发 + 自动回收
- Agent 产物文件下载与落库
- 配置化（Agent / 记忆库按环境切换）
- 跨库包裹拦截查询
- 人工回填接口
