# Spec: 托管工单分析（managed-work-order-analysis）

Status: done（2026-12-23；代码 ehub-ai-workbench master f1f3d476，`payload` 回退改动在工作区待提交；验收口径：`mvn -o compile` 通过，工单域单测 28 条于 `payload` 回退前通过；真实凭证全链路验收待跑，见 03；05 为后续工单）
PRD: [plans/managed-work-order-analysis-prd.md (v1.5)](../../plans/managed-work-order-analysis-prd.md)
访谈记录: [plans/managed-work-order-analysis-interview.md](../../plans/managed-work-order-analysis-interview.md)（Q1–Q30 + 预访谈 P1–P8）
取数口径: [work-order-query.md](work-order-query.md)（与本 spec 同目录）
上游需求: TAPD [9955 记忆自动抽取与分类写入](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009955)，父需求 [9948](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009948)
Created: 2026-12-21
Workspace: ehub-ai-workbench（实现代码库）/ ehub-ai-workbench-prd（本 spec）

工单（2026-12-23 收缩定稿：01–04 已完成并合入代码；05 登记本版本收缩掉、待恢复的三项）：
- [01 审批任务只读实体与工单取数](issues/01-approval-entities-and-query.md) — 已完成（2026-12-21）
- [02 执行日志复用与工单 Markdown 组装](issues/02-task-table-and-markdown.md) — 已完成（2026-12-21）
- [03 提交与投递接口（内嵌 SDK 调用）](issues/03-submit-collect-api.md) — 已完成（2026-12-21；**回收部分已收缩**，见 05）
- [04 术语登记与文档收口](issues/04-glossary-and-docs.md) — 已完成（2026-12-23）
- [05 回收闭环与记忆库挂载恢复](issues/05-collect-and-memory-mount.md) — ready-for-agent（后续工单，不在本次收敛范围）

```mermaid
flowchart LR
    T01[01 取数] --> T02[02 日志复用+Markdown]
    T02 --> T03[03 提交投递]
    T03 --> T04[04 文档]
    T03 -.收缩后待恢复.-> T05[05 回收+记忆库]
```

术语依据：仓库根 [GLOSSARY.md](../../GLOSSARY.md) 与 [CONTEXT.md](../../CONTEXT.md)。

---

## Problem Statement

「一人一分身」要求每个采购系统账号有一份百炼记忆空间，作为个人 Agent 的数据底座。记忆的来源是采购员处理过的工单：物流赔偿、物流查询、商品补发、退款申请四类售后审批任务办结后，其表单项、处理消息、关联采购订单的商品与留言，承载了「这类问题当时是怎么处理的」。

这些工单目前只躺在采购系统的审批表和订单表里，没有任何链路把它们变成可复用的记忆。记忆空间的写入侧缺少一个可运行的最小闭环：**从工单到记忆**这一段没有打通。

同时，工作台现有的分析骨架是同步单轮语义（调用 → 立即拿结果 → 落库），而百炼托管 Agent 的分析是长任务（提交后在平台侧异步运行数分钟），两者不匹配。要接入托管 Agent，需要一条独立的「提交」流程。

## Solution

在工作台新建**托管工单分析域**，用百炼托管 Agent 跑长任务分析：

1. 运营通过接口指定时间窗，提交一批已办结的售后审批工单。
2. 工作台从 tenant 库按工单维度取数（单表 `IN` 批量查，不做多表 JOIN），每个工单组织成一个 Markdown 文件。
3. 文件流式上传到百炼工作空间，批量轮询到可用后经统一调用入口创建会话、发送分析指令。
4. 提交接口立即返回会话 ID 与调用链路 ID，调用轨迹落 `ai_agent_invoke_log`（由 `agent` 侧审计链路统一写入）。
5. 本版本**不做回收**：终态由 `agent.agentsession` 回看接口按会话 ID 实时透传平台事件。

本版本目标是**打通提交这段流程**。配置项写在 `yml`，不做定时触发、不做重试告警、不做长任务抽象。

```mermaid
sequenceDiagram
    participant U as 运营
    participant C as Controller
    participant S as WorkOrderAnalysisService
    participant I as AgentAppInvoker
    participant B as 百炼托管 Agent
    participant DB as ai_agent_invoke_log

    U->>C: 提交（时间窗）
    C->>S: submit
    S->>S: 取数（7 表 + 物流）
    S->>S: 工单数 = 0 拒绝
    loop 每个工单
        S->>B: 流式上传文件
        B-->>S: file_id，status=checking
    end
    S->>S: 批量轮询全部文件可用（6 轮 × 1s）
    S->>I: invoke(app_code, request)
    I->>B: 建会话（文件资源）+ 发指令
    B-->>I: accepted，extra.sessionId
    I->>DB: 投递成功 → SUCCESS + finish_reason=accepted
    I-->>S: traceId + response
    S-->>C: sessionId，traceId，workOrderIds
    C-->>U: 200
```

## User Stories

### 提交

1. 作为运营，我想通过接口提交一个时间窗内的售后审批工单进行分析，以便把工单处理经验沉淀到记忆空间。
2. 作为运营，我想提交接口立即返回会话 ID 与调用链路标识，以便不用等待长任务完成就能继续其它操作。
3. 作为运营，我想提交时时间窗内没有工单会被明确告知，以便确认时间窗是否正确。
4. 作为运营，我想文件上传后等待可用的时间有上限，以便平台审核卡住时接口不会无限挂起。
5. 作为运营，我想文件上传被平台拒绝（如类型不允许）时任务直接失败并记录原因，以便排查是文件内容还是平台问题。
6. 作为运营，我想会话创建或发消息失败时不返回会话 ID，以便不留半成品状态。
7. 作为运营，我想同一时间窗可以重复提交，以便测试阶段能重跑同一批工单。
8. 作为运营，我想提交返回的工单 ID 列表与实际挂载的文件数一致，以便核对取数是否正确。

### 取数与文件

9. 作为运营，我想每个工单的取数内容有稳定的 Markdown 结构，以便 Agent 能可靠理解字段含义。
10. 作为运营，我想工单文件开头带工单 ID 和审批类型，以便 Agent 在回复里能引用。
11. 作为运营，我想工单文件包含表单项、处理消息、采购订单、订单商品、订单留言、订单商品项留言、物流信息（国内 + 国际）七个板块，以便 Agent 拿到完整上下文。
12. 作为运营，我想某个板块无数据时显示「无」而不是省略，以便 Agent 区分「没有」和「没取到」。
13. 作为运营，我想订单留言按时间顺序排列，以便 Agent 理解处理的时间线。
14. 作为运营，我想整单留言和商品项留言在同一板块内可区分，以便 Agent 知道留言是针对订单还是针对某个商品。

### 会话与指令

15. 作为运营，我想发送给 Agent 的指令列出所有文件的沙箱路径，以便 Agent 能找到文件。
16. 作为运营，我想指令要求 Agent 在回复中给出结论而不是只写文件，以便事后能直接拿到分析文本。
17. 作为运营，我想分析维度（分类规则、输出格式）由 Agent 自身提示词定义，以便调整规则不用改代码。

### 回看（替代回收）

18. 作为运营，我想事后按会话 ID 查看会话状态与事件流，以便确认 Agent 是否跑完、拿到分析文本。
19. 作为运营，我想回看接口原样透传平台 JSON，以便平台字段扩展时后端不需要跟着改。

### 边界

20. 作为开发，我想托管会话的创建与发消息经统一调用入口，以便复用应用解析与调用审计。
21. 作为开发，我想新增的包都有 `package-info.java`，以便符合工作台的架构约定。
22. 作为开发，我想工单分析域不经过 `AnalysisExecutor`，以便不被同步单轮契约束缚。

## Implementation Decisions

### D1. 架构落点（Q17，2026-12-23 收缩定稿）

| 包 | 动作 | 职责 |
|---|---|---|
| `analysis.workorder` | 新增 | 工单分析域：Controller / Service（取数、Markdown 渲染、提交编排）/ vo。**百炼 SDK 直接调用只保留文件上传与可用性轮询**；建会话与发消息走统一入口 |
| `agent.llm.agentapp` | 补充 | 新增 `DashscopeAgentStudioSessionClient`（`AppKind.BAILIAN_MANAGED`）：托管会话创建、资源挂载、首条消息发送 |
| `agent.agentsession` / `agent.external.agentsession` | 新增 | 会话 / 事件 / 文件的只读回看（纯 HTTP，原样透传平台 JSON） |
| `external.tenant` | 补充 | 订单物流只读镜像（审批四表已存在） |

`analysis.workorder` 受 `AnalysisArchTest` 切片规则约束：不得依赖其它业务域，只可依赖 `aiinfra` / `core` / `config` / `external` / `api` / `agent.runtime`（经 named interface）。

本版本收缩项（实现已如此，恢复见工单 05）：回收接口与终态判定、会话归档、记忆库挂载、单批工单数上限。

**审计表不扩域内入参列**：`ai_agent_invoke_log` 保持原结构；会话 ID 存 `response_json.extra.sessionId`，工单域入参（时间窗 / 工单 ID 列表）由提交入口即时解析，不额外落库。

### D2. 取数口径（Q7、Q20）

按 [work-order-query.md](work-order-query.md) 的「工单维度、单表 `IN` 批量查」原则，砍掉跨库包裹拦截与处理人维度。tenant 单库 7 张表各查一次，外加订单物流：

| 顺序 | 表 | 条件 | 产出 |
|---|---|---|---|
| 1 | 审批任务主表 | `opt_type = 1` AND `approval_id IN (46,47,48,49)` AND `status IN (3,4)` AND `upd_time >= start AND upd_time < end` | 工单列表，每条含 `task_id`、`approval_id`、`opt_id`（采购订单 ID）、发起人、状态、时间 |
| 2 | 审批表单项值 | `task_id IN (...)` | 每单的表单项值 |
| 3 | 审批表单项定义 | `id IN (去重后的 item_id)` | 字段名与类型 |
| 4 | 审批任务消息 | `task_id IN (...)`，按 `crt_time` 升序 | 每单的处理消息 |
| 5 | 采购订单 | `id IN (去重后的 opt_id)` | 订单基础信息 |
| 6 | 订单商品项 | `order_id IN (...)`，按 `order_id, id` 升序 | 商品明细 |
| 7 | 订单留言 | `order_id IN (...)`，按 `order_id, crt_time` 升序 | 整单留言（`og_id = 0`）与商品项留言 |
| 8 | 订单物流 `orders_logistics` | `order_id IN (...)`，按 `order_id, type, id` 升序；国内（`type = 1`）/ 国际（`type = 2`）组装时拆分 | 每条物流记录 + 经 `WaresHouseServiceApi` 查得的轨迹节点（时间升序） |

- **物流信息**：每条记录用 `tracking_number`（空则回退 `initial_tracking_number`）调 `getLogisticsInformation` 查轨迹，解析口径对齐 `intllogistics` 域。单号为空、调用失败、无轨迹均返回空轨迹，不阻断取数。
- `IN` 列表不分批（Q20）：工单数本版本不设上限。
- 表 1–7 的实体与 Mapper 已存在于 `external.tenant`；表 8 为已落地的新增。
- 时间窗左闭右开，接口入参为 `LocalDateTime`。
- `approval_id` → 类型名在代码内映射（`WorkOrderInputQueryService.ApprovalType`），不关联 `approval_base_info`。
- `opt_type = 1` 等于「采购订单」：已由实体注释确认。

### D3. 工单文件格式（Q8、Q15）

- 一个工单一个 Markdown 文件，文件名 `work_order_{task_id}.md`，UTF-8。
- 挂载路径 `/uploads/work_orders/work_order_{task_id}.md`；沙箱内实际路径 `/mnt/session/uploads/work_orders/work_order_{task_id}.md`，只读。
- 文件结构（每个板块一个二级标题，表格用 Markdown 表格）：

```
# 工单 {task_id}

- 审批类型：{类型名}（approval_id={approval_id}）
- 采购订单 ID：{opt_id}
- 发起人 ID：{user_id}
- 状态：{完成 / 已拒绝}
- 创建时间：{crt_time}
- 办结时间：{upd_time}

## 表单项
## 处理消息
## 采购订单
## 订单商品
## 订单留言
## 订单商品项留言
## 物流信息
### 国内物流
### 国际物流
```

- 板块无数据时表格位置写一行「无」，不省略板块（US12）。
- 整单留言（`og_id = 0`）与商品项留言（`og_id != 0`）分两个板块，各为两列表格。
- **物流信息板块**：分「国内物流」「国际物流」两个三级标题，各一张九列横表；轨迹节点按时间升序以 `<br>` 拼入最后一列，无轨迹写「无」。
- **码值转换**：订单类型 / 订单状态 / 商品状态 / 物流状态经 `external.tenant.enums` 转展示文案，未命中回退原值。
- 发起人只输出 `user_id`，不输出姓名；空值统一写「-」；单元格 `|` 与换行转义。
- 单文件超长不做截断。

### D4. 会话与指令（Q5、Q12、Q14，收缩定稿）

- 挂载资源：**本版本只挂工单文件**（`{type: file, file_id, mount_path}`）。
- 文件上传后**批量轮询**：全部上传完毕后，每轮检索尚未 `available` 的文件；已可用的移出待校验集合；任一文件被拒立即抛错；上限 6 轮、间隔 1 秒，超时抛错。
- 建会话与发消息走 `AgentAppInvoker.invoke(appCode, request)`：
  - `appCode = work_order_analysis`（`ai_agent_setting.app_code`），解析到 `AppKind.BAILIAN_MANAGED`
  - `request.messages` 只放一条用户纯文本指令
  - `request.extra` 含 `title` 与 `resources`；Agent / 环境从**应用级参数**读取（`extra.agentId` / `environmentId`），不进 yml
  - 适配器只发送第一条消息；要求用户角色、非空纯文本，否则在触达 SDK 前抛参数错误
- 返回：`AgentInvokeResult.traceId()` 为调用链路标识；`response.extra.sessionId` 为平台会话 ID。缺 `sessionId` 视为失败。
- 指令模板（Service 常量）：表格列出每个工单的 ID / 类型名 / 沙箱路径，要求逐单分析并在回复中直接给出结论，不要只写入文件。
- 分析维度、分类规则、输出格式由 Agent 自身系统提示词定义（US17）。

### D5. 会话资源上限（Q16，**收缩**）

- **本版本不设单批工单数上限**（原 7 单上限随回收需求一并收缩）。
- 工单数 = 0 → 抛参数错误，提示「时间窗内无已办结工单」。
- 风险：工单数过多会超平台「每会话 8 项资源」上限，由平台拒绝走失败路径；恢复回收时（工单 05）需一并重新决策上限。

### D6. 执行日志复用 `ai_agent_invoke_log`（Q9、Q11，收缩定稿）

**不新建表**，复用 `ai_agent_invoke_log`，但写入口径与终态语义按**投递**理解：

| 语义 | 列 | 本版本填法 |
|---|---|---|
| 调用链路标识 | `trace_id` | 由 `AgentInvocation.start()` 生成；调用方从 `AgentInvokeResult.traceId()` 取 |
| 任务类型 | `app_code` | `work_order_analysis` |
| 应用类别 | `app_kind` | `BAILIAN_MANAGED` |
| 流式标记 | `is_stream` | `0` |
| **执行终态** | `outcome` | **投递成功即 `SUCCESS`**，`finish_reason = accepted`；请求 / 响应全文存档 |
| Agent / 资源 / 指令 | `request_json` | 含 `extra` 中的 Agent / 资源列表 |
| 会话 ID | `response_json` | 含 `extra.sessionId` |
| 工单域入参 | 不落库 | 提交入口即时解析，不单独存储 |

**写入口径**：调用轨迹由 `agent` 侧审计链路（`AgentInvokeLogHook` 经 `AgentAppInvoker`）落库，工单域不直插审计表。

**托管任务终态不回写**：平台侧运行状态经回看接口实时查询，`outcome` 状态机（`RUNNING → SUCCESS / ERROR`）随回收一起收缩到工单 05。

**副作用**：审计页 `/setting/agent/audit` 按 `app_code = work_order_analysis` 可查到本次投递；`package-info` 需说明该行只代表投递成功。

### D7. 回看（替代回收）

回收接口**已收缩**。终态查看由 `agent.agentsession` 承担：

| 接口 | 说明 |
|---|---|
| `GET /setting/agent/bailian/session` | 取会话对象（状态 / `stop_reason` / `metadata`） |
| `GET /setting/agent/bailian/session/events` | 取会话事件流（按 `limit` / `order` / `page` 分页） |
| `GET /setting/agent/bailian/files` | 取会话沙箱文件列表 |

- 三个接口响应原样透传平台 JSON（`RawJsonResponse`），后端不建模 DTO。
- 定位键 `sessionId` 由前端从审计响应 `response_json.extra.sessionId` 解析后传入。
- 回收 / 终态判定 / 会话归档 / 失败原因落库 → 工单 05。

### D8. 接口契约（Q13、Q23，收缩定稿）

| 接口 | 方法 | 路径 | 入参 | 返回 |
|---|---|---|---|---|
| 提交 | POST | `/work-order/managed-analysis/submit` | `{startTime, endTime}` | `{sessionId, traceId, workOrderIds}` |

- 网关前缀 `/api/ai`，与现有 Controller 一致。
- 入参校验：`startTime` / `endTime` 非空且 `start < end`。
- 鉴权走网关统一鉴权，不加角色限制。
- **回收接口已删除**（原 `/collect`）。

### D9. 配置（Q18，实现修订）

连接凭证 `api-key` / `workspace-id` / `region` 在 yml；Agent / 环境 / 记忆库标识**不进 yml**，由应用级参数传入。本版本不做配置热更新。

### D10. 文档（Q21、Q22）

- 工单域 `package-info.java`：职责 / 结构 / 边界；「已知边界例外」登记「SDK 直接调用，流程验证阶段，收敛路径：封装后移除例外」。
- `analysis/package-info.java` 业务域列表加 `workorder`。
- ~~`agent.audit/package-info.java` 补 `payload` 写入口径~~（已取消：不引入该列）。
- `external.tenant` 的 `package-info` 补审批四表。
- DDL：**不扩列**，`docs/sql/ai_agent_invoke_log.sql` 保持原结构。
- 术语登记进 `GLOSSARY.md`（托管会话 / 托管任务日志 / 工单分析任务 / 记忆实体 ID），`CONTEXT.md` 补托管会话条目。
- **架构守护测试不在本版本验收范围**：`AnalysisArchTest` 的 dashscope 规则、`ArchitectureTest` 的存量违规均为基线问题，`package-info` 登记例外即视为收口。

## Testing Decisions

### 测试口径（2026-12-22 收缩后已补单测）

SDK 调用已收敛到 `WorkOrderAnalysisService` 的 `protected` 方法与 `agent.llm.agentapp` 适配器内，单测用 spy / mock 覆盖。

| 范围 | 验收方式 |
|---|---|
| 取数 | 真实 tenant 库，时间窗内有工单时能查到完整数据 |
| Markdown 组装 | 单测：八板块顺序、无数据「无」、空值「-」、物流两分支 |
| 提交编排 | 单测：参数校验、工单数 0、请求组装（`resources` / 指令）、平台异常透传、缺 `sessionId` 报错 |
| 全链路 | 真实凭证：提交 → `sessionId` / `traceId` → 控制台会话与挂载文件 → 回看接口取事件 |

### 可选：真实 API 冒烟

本版本**不需要单独写冒烟测试类**——提交接口的全链路验收本身就是真实 API 冒烟。

## Out of Scope

（全部移入工单 05 或后续版本）

- 回收接口与终态回写（原 `collect`）
- 会话归档、失败原因落库、`error_msg` 截断
- 记忆库挂载（`memory_library` + `entity_id`）
- 单批工单数上限
- 定时触发与自动回收（P7、Q3-E）
- 失败重试与告警（Q6）
- 重复提交幂等（Q10）
- 长任务抽象 / 通用托管任务骨架（P7）
- 跨库包裹拦截查询（`customer_100.return_order`）与处理人维度（Q7）
- Agent 产物文件下载（Q5）
- 人工回填接口（`requires_action` 的处理）（Q11）
- 配置热更新、按账号灰度开关（P8）
- 接口角色限制与分级权限（Q23，属 9954 管理侧）
- 记忆条目的查看、干预、清理（属 9954）
- 工单分析结果的列表 / 详情查询接口
- SSE 实时事件流（用轮询 / 回看代替）

## Further Notes

### 与实现的对齐记录（2026-12-23）

本 spec 的 D4 / D5 / D6 / D7 / D8 已按**已合入代码**回写，取代 2026-12-21 评审稿中「回收 + 记忆库 + 7 单上限」的表述。收缩原因：先把提交链路打通并合入，回收闭环等待真实凭证验证后再恢复（工单 05）。另：审计表不引入 `payload` 一类域内入参列，已扩的列与实体字段回退。

**收敛记录（2026-12-23）**：01–04 完成；03 的真实凭证验收项未勾选（需实跑）；05 保持 ready-for-agent；未归档。

### 对上游 spec 的影响

本 spec 可部分回答 [memory-management/spec.md](../memory-management/spec.md) 第 7 节的阻塞项：

- **阻塞项 3（9955 事件源）**：实现为「按时间窗扫审批任务表」，口径见 D2。
- **阻塞项 1 / 2（程序化创建记忆空间 / 条目 API）**：托管 Agent Memory Store 与百炼记忆库是两套资源；本 spec 暂未消费挂载能力（工单 05），条目 API 归属仍需在 `memory-management` spec 明确。
- **阻塞项 6（`account_memo` 归属）**：本版本不传 `entity_id`；正式版本必须回到 spec 统一口径。

### 术语

域术语已登记进仓库根 [GLOSSARY.md](../../GLOSSARY.md)「托管工单分析域」小节（托管会话 / 托管任务日志 / 工单分析任务 / 记忆实体 ID）。**注意**：`app_code` 常量实际值为 `work_order_analysis`（小写下划线），文档中出现的 `WORK_ORDER_ANALYSIS` 为枚举写法，代码以常量为准。

### 后续版本候选

- 工单 05：回收闭环与记忆库挂载恢复
- 定时触发 + 自动回收
- Agent 产物文件下载与落库
- 分析结果查询接口（列表 / 详情）
- 配置化（Agent / 记忆库按环境切换）
- 跨库包裹拦截查询
- 人工回填接口
- 工单分析结果 → 记忆条目（对接 9954 管理侧）
