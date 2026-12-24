# AI 工作台领域术语表（GLOSSARY）

本工程所有 PRD、需求文档、spec 中使用的领域术语以本表为准。定义力求紧凑：说清术语**是什么**，而不是它做什么。后续新增或澄清的领域术语统一补充到本表。

## 采购域（ehub）

**88生意通（88 Trade）**：
1688 平台面向大额/定制类线下采购的担保交易与电子合同能力（公测中，API 逐步开放）。在本系统中作为一种付款单类型与采购单链路上的交易方式存在。
_避免_：担保交易（口语可用，正式文档用「88生意通」）、生意通、88担保

## 百炼平台侧

**百炼（Bailian）**：
阿里云大模型服务平台，本系统的上游能力提供方。
_避免_：DashScope 平台、阿里 AI 平台

**Agent（智能体应用）**：
在百炼平台发布的应用编排单元（知识库+提示词+工作流）。本系统通过 `appId` 调用它，不感知其内部编排。
_避免_：机器人、助手、应用（歧义时）

**sessionId（百炼会话标识）**：
百炼 Agent 侧维持多轮上下文的会话标识，由 Agent 响应返回。本系统将其回写到会话组，作为续聊依据。
_避免_：记忆 ID（memoryId 是另一个概念）、会话组 ID

**memoryId（记忆体标识）**：
百炼平台的长期记忆体资源标识。v1 不使用（不调用记忆体接口）。
_避免_：与 sessionId 混用

**dashscope-sdk-java**：
百炼官方 Java SDK，本系统通过其 `Application.streamCall` 发起流式调用。
_避免_：手写 OkHttp+SSE（老项目旧方案，已废弃）

## 托管工单分析域（ehub，PRD：managed-work-order-analysis）

**托管会话（Managed Session）**：
百炼托管 Agent 的一次独立运行实例，标识 `sesn_xxx`，创建时快照 Agent 版本并挂载资源。本系统以提交方式驱动，投递后按会话 ID 回看终态。
_避免_：sessionId（那是百炼 Agent 应用的多轮上下文标识）、会话组（那是本系统的对话主题）

**托管任务日志（Managed Task Log Entry）**：
托管 Agent 一次执行在 `ai_agent_invoke_log` 中的一行，`trace_id` 为工作台生成的调用链路 ID，`app_code` 标识任务类型。该表不扩域内入参列——会话 ID 在 `response_json` 的 `extra.sessionId`，域内入参不单独落库。
_避免_：状态表（它复用调用日志，不是独立表）、分析批次

**工单分析任务（Work-Order Analysis Task）**：
托管任务在工单域的实例，`app_code = work_order_analysis`；入参（时间窗 / 工单 ID 列表）由提交入口即时解析，不额外落库存储。
_避免_：托管任务（那是通用概念）、长任务（泛称）

**记忆实体 ID（entity_id）**：
百炼记忆库中按实体隔离的标识，挂载 `memory_library` 时指定，决定本次分析写入哪个实体的记忆空间。
_避免_：账号 ID（本版本手动填写，不一定是账号）、memoryId（那是另一个概念）

## 本系统领域模型

**会话组（Conversation）**：
用户视角的一次完整对话主题，对应表 `ai_conversation`，主键 `conversationId`。归属创建用户，是数据隔离与计费统计的单元。
_避免_：会话、对话、session（与百炼 sessionId 冲突）

**对话内容（Conversation Content）**：
会话组内的一条消息（user 或 assistant），对应表 `ai_conversation_content`。每轮对话产生两条。
_避免_：消息记录、聊天记录

**一轮对话（Chat Turn）**：
一次用户输入及其触发的完整 Agent 回复过程。正常/断连/错误三种结局均产生落库记录。
_避免_：一次请求、一次交互

**增量分片（Incremental Chunk）**：
`incrementalOutput=true` 时百炼每次推送的文本片段，SSE `message` 事件逐个下发，前端自行拼接。
_避免_：全量文本、流片段

**隐式创建（Implicit Creation）**：
会话组不设独立创建接口，首轮对话（不传 `conversationId`）时自动建组。与「显式创建」相对。
_避免_：自动建会话

### 定时任务

**定时任务（Scheduled Task）**：
由业务用户配置名称、提示词和 cron 计划，并按计划周期性请求 Agent 的可管理任务。任务拥有唯一归属用户和绑定会话组。
_避免_：定时器、后台脚本

**任务执行轮次（Task Execution Run）**：
定时任务因一次调度触发或一次手动执行而产生的完整执行过程，从抢占成功开始，到执行成功、失败、超时或异常终止结束。
_避免_：任务请求、调度事件

**执行状态（Run State）**：
描述任务当前是否有执行轮次占用的控制状态。v1 只有 `IDLE`（空闲）和 `RUNNING`（执行中）两种状态；它不同于记录上一轮结果的成功/失败结局。
_避免_：任务状态（容易与启停状态或最近执行结局混淆）

**僵死任务（Stale Running Task）**：
执行状态持续为 `RUNNING`，且从本轮执行开始时间起超过 `runningStaleMinutes` 的任务。它表示任务可能因执行实例被终止而留下了未清理的执行状态，不等同于一次正常的执行失败。
_避免_：超时任务、失败任务（调用超时或调用失败有独立的失败结局）

**僵死复位（Stale-Run Reset）**：
将僵死任务的执行状态从 `RUNNING` 恢复为 `IDLE`，以释放后续执行资格的恢复动作。v1 复位不补跑，且必须保证不会覆盖已经结束或已被其他实例处理的执行轮次。
_避免_：重试、补偿执行

## 协议与错误

**SSE（Server-Sent Events）**：
`text/event-stream` 单向流式推送协议。本系统唯一的前端对话通道。
_避免_：WebSocket（双向，不采用）

**SSE 事件协议（Event Protocol）**：
本系统定义的三事件协议：`message`（增量分片）/ `error`（异常，含 code）/ `end`（正常结束 + 累计 token 汇总）。
_避免_：无名事件（现状旧方案）

**断连回收（Disconnect Cleanup）**：
客户端断开后，服务端取消百炼流订阅、停止拉取，并按「中断轮次」落库的过程。
_避免_：取消请求、清理连接

**中断轮次（Interrupted Turn）**：
因客户端断连被取消的一轮对话，`params` 标记 `{"interrupted":true,...}`，assistant 落库已收到的部分文本。
_避免_：失败轮次（那是 error 轮次）

**错误轮次（Error Turn）**：
百炼调用失败或空回复的一轮对话，`params` 标记 `{"error":true,"code":...}`。
_避免_：中断轮次、异常对话

**参数错误（PARAM_ERROR）**：
流式开始前的入参校验失败（`prompt` 空白/超 8000 字符、`type` 非 CHAT），走统一异常包装返回普通 JSON，不发 SSE。
_避免_：校验异常

## 角色与流程

**业务用户（Business User）**：
持有有效 JWT 的终端用户，会话组的唯一归属者。v1 唯一认证主体。
_避免_：租户用户、会员

**UserContext**：
认证过滤器解析 JWT 后写入的 ThreadLocal 用户上下文。跨线程（异步线程池）传递需「主线程捕获-异步线程重建」。
_避免_：会话上下文、AuthUser（那是过滤器）

**捕获-重建（Capture-Rebuild）**：
主线程读取 UserContext 快照、异步线程恢复的 ThreadLocal 传递模式，SSE 长任务的标准姿势。
_避免_：ThreadLocal 透传（未明确机制的说法）

**用户画像领域（原客户画像领域）**：

> 现役模块为「用户画像（customer-profile，新用户转化）」，决策溯源见 `.scratch/archive/2026/customer-profile/customer-profile-interview.md`（Q1–Q28）。原 customer-profile-sales / customer-profile-ops 两模块已于 2026-08-26 废弃、2026-08-27 删除（git 历史可溯）。

## 客户卡点定位域（ehub，spec：customer-profile-stuck-locator）

**卡点记录（Stuck Point）**：
客户在**采购端履约链路**上的异常快照，对应表 `ai_customer_stuck_point`；粒度 = **每客户一条**，命中「付款异常 / 履约异常」任一即入表，按 `customer_id` 覆盖式 upsert 只留最新态。记录本身只承载候选信号聚合的结果与 LLM 结论，订单/采购事实不落本表（展示与追溯直查来源表）。
_避免_：异常清单（异常由 LLM 判定，信号只负责入池）、卡点表（泛指，不指代表名）、客户卡点（易与画像池记录混淆）

**付款异常（Payment Stuck）**：
客户已付款，但采购端**无有效采购记录**（交易号 `third_order_id` 为 null 或 < 10000000000000），或采购响应时效超过阈值。对应信号 A。判定以候选 SQL 命中为前提，是否确认为异常由 LLM 结合订单上下文判断。
_避免_：未下单异常（口径宽泛）、付款失败（那是支付链路问题，非采购响应问题）

**履约异常（Fulfillment Stuck）**：
采购已下单，但**未付款**或**付款超时**（> 30 分钟），辅以「订单创建 → 采购下单 > 30 分钟」的超时下单信号。对应信号 B。
_避免_：未进入付款成功/取消终态（旧表述，口径含糊）、超时未付款（只覆盖一段）

**履约风险等级（Fulfillment Risk Level）**：
LLM 对单个客户采购端履约风险给出的分级结论，枚举 `HIGH / MEDIUM / LOW / NONE`（中文「高/中/低/无」，对齐画像域中文枚举习惯），落库于 `risk_level` 单列，用于列表筛选与着色。
_避免_：风险分（非数值）、卡点等级（那是候选信号强度，不是 LLM 结论）

**履约异常概览（Fulfillment Stuck Overview）**：
LLM 对单个客户输出的**最相关的 1–5 条**风险因子集合，每条含 `factor`（因子名）/ `detail`（量化事实）/ `reason`（可选成因），整包序列化进 `summary`（json）。因子只能取自候选信号与订单/采购事实，不得虚构。
_避免_：异常原因（那是人工判断）、概览列表（未指明条数与字段结构）

## 国际物流监控域（ehub，PRD：intl-after-sales-monitor-p1）

**动作词表（Action Vocabulary）**：
国际物流监控两侧比对的统一处置动作集合，共 9 项：物流赔偿、物流查询（轨迹查询）、商品补发、退款、重发、重派、放行、换渠道、修改地址。系统常量，两侧共用。
_避免_：建议动作词表、操作类型（与规则侧旧枚举混淆）

**建议动作（Suggested Action）**：
AI 分析对单个监控订单给出的处置建议，从动作词表中多选；词表外输出视为解析失败。
_避免_：AI 动作、处置建议（自由文本时代的说法）

**售后命中标记（After-sales Hit Marker）**：
同步 job 时点上一条监控数据命中的售后配置动作集合，以 JSON 快照（配置 ID + 动作 + 命中条件）落于监控表。
_避免_：规则命中（口径含糊）、命中规则（倒装易与配置本身混淆）

**AI 监控分析表（AI Monitor Analysis Table）**：
国际物流监控场景专用的 AI 分析落库表，建在 tenant 库；每单仅最新一版，覆盖式写入；分析执行与查询接口归 ehub-ai-workbench 服务。决策溯源见 `.scratch/archive/2026/intl-after-sales-monitor-p1/intl-after-sales-monitor-p1-interview.md`（Q18–Q21、Q28–Q36）。
_避免_：ai_task_progress 国际监控部分（已停写）

**数据工具（Data Tool）**：
下游 MCP 统计服务暴露的、面向单一业务问题的客户数据查询工具。v1 仅 1 个（新用户信息：`customer`+`customer_extend` 两表合并 + 消费状态字段）；统计口径归数据属主。
_避免_：原子工具（易误解为按指标切分）、指标接口

**画像技能（Profiling Skill）**：
配置于百炼 Agent 侧、规定画像分析规则/输出结构/数据获取策略（含转化阶段硬分流）的指令资产；本仓库镜像文件为其**单一事实源**，变更走 PR review 后手动同步百炼。
_避免_：提示词（过于宽泛）、技能配置

**指标包（Metrics Bundle）**：
画像所需的指标全集的**逻辑概念**：由数据工具结果按画像技能规定的调用序列拼装而成，不对应单一工具返回值。
_避免_：指标接口返回值

**画像客户（新用户，Profiled Customer）**：
已注册且未消费（无已支付订单）的平台客户，用户画像的分析对象；首单支付成功即出池，出池后画像冻结保留可回看。画像对全体内部用户可见，不服从业务用户归属隔离。
_避免_：业务用户（那是本系统登录主体）、销售线索（对象要求绑定+消费的旧口径，已废弃）

**转化阶段（Conversion Stage）**：
画像硬分流维度：未绑店 / 已绑店未首单，决定策略与话术的生成方向，也是画像列表第五筛选键。
_避免_：生命周期（那是已废弃运营画像的分层维度）

**用户画像（Customer Profile）**：
面向销售转化的画像产出：三项 AI 评分（leadQuality/intentHeat/followPriority）+ 规则计算的 infoCompleteness + 线索速读/转化策略/销售话术。强校验失败即弃，无降级落库形态；覆盖式只留最新。
_避免_：销售画像/运营画像（两旧模块术语，已随模块废弃）、FALLBACK 画像（已废弃的降级落库形态）

**双列表架构（Dual-List Architecture）**：
老系统检索列表（找客户 + 行内触发生成）+ 本服务画像列表（仅已生成客户，服务端五筛选排序）并存的 v1 前端形态。
_避免_：单列表（老系统无画像数据，本服务列表发现不了未生成客户）
