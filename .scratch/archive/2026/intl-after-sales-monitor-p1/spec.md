# Spec: 国际端售后监控第一期（AI 建议动作标准化 × 售后命中标记 × 人工比对 × AI 分析迁 workbench）

Status: ready-for-agent
Source PRD: `./intl-after-sales-monitor-p1-prd.md`（v0.5，2026-09-17）
决策溯源: `./intl-after-sales-monitor-p1-interview.md`（Q1–Q41）；架构取舍与否决备选见 `./intl-after-sales-monitor-p1-prd.md` Implementation Decisions「能力迁移」条
Created: 2026-09-17
Workspace: ehub（迁出侧 + 命中标记）/ ehub-ai-workbench（迁入侧）/ ehub-web（网关路由 + 前端）/ ehub-ai-workbench-prd（本 spec）

## Problem Statement

国际物流监控当前有两条互相独立的数据线：规则侧由自动售后配置驱动各异常 Executor 筛出需售后订单；AI 侧由 ehub 单体内的分析服务消费老 MQ 队列做分析、结果落 `ai_task_progress`。业务与系统同时面临四个问题：

- **AI 输出不可比**：AI 建议动作是自由文本，没有约定动作词表，无法与售后配置命中结果对齐
- **规则命中不可见**：监控同步 job 消费了售后配置，但命中了哪些售后没落数据，监控台看不到
- **两线无法比对**：监控列表上无法并排看到同一订单「售后命中动作」与「AI 建议动作」
- **AI 能力错位**：国际物流监控 AI 分析留在 ehub 单体（老交换机、fastjson、自动 ack、无 DLQ），而平台的 AI 职责已归 ehub-ai-workbench 服务（新拓扑、手动 ack + DLQ、直连库先例）

在父需求（国际物流监控+主动售后）落地置信度分级与主动售后之前，必须先统一两侧动作语义、同屏展示，并把 AI 分析能力迁到正确的服务上，否则后续验证没有统一比对语言、AI 能力继续散落两处。

## Solution

四件事，围绕「动作」这个统一语言，AI 分析侧整体落 ehub-ai-workbench：

1. **AI 建议动作标准化**：重写国际物流监控 AI 分析提示词与输出结构，AI 从 9 项约定动作词表中给出**多选**建议动作（独立字段，不再自由文本）+ 风险等级，保留生产现有 6 字段输出；建议动作任一项越出词表视为解析失败
2. **AI 分析能力迁 workbench**（Q28–Q37）：MQ 消费（ehub 发布侧改发 `ai.analysis` 交换机、新路由键 `analysis.monitor.intl-logistics`）+ 定时全量扫描 + 分析执行 + AI 监控分析新表（tenant 库，建议动作独立字段，每单仅最新覆盖式）+ 分析结果查询接口（含 intIndex 列表查询）全部归 workbench；发布即切换，存量重分析，稳定后删 ehub 旧链路
3. **售后命中标记**：监控同步 job（仍归 ehub）执行时对每条监控数据计算命中的售后配置，以 JSON 快照落监控表
4. **监控列表展示与筛选**：intIndex 列表查询迁 workbench（同库 join 监控表与分析表），新增一列并排展示售后命中动作 tag 与 AI 建议动作 tag，**不自动判一致性**，人工比对；支持按 AI 建议动作筛选

动作词表（两侧统一语义，共 9 项）：物流赔偿、物流查询（轨迹查询）、商品补发、退款、重发、重派、放行、换渠道、修改地址。前 4 项在售后配置侧更名对齐，后 5 项仅 AI 侧使用。

## User Stories

1. As a 售后运营人员, I want AI 分析输出的建议动作限定在约定动作词表内并可多选, so that 我能以统一语言理解 AI 建议而不被自由文本干扰
2. As a 售后运营人员, I want 动作词表外的输出被判定为解析失败并按失败路径处理, so that 词表约束是硬约束而非展示层过滤
3. As a 售后运营人员, I want 监控列表每行看到该订单命中了哪些售后配置动作, so that 我知道规则侧已经安排了什么处置
4. As a 售后运营人员, I want 同一行并排看到售后命中动作 tag 与 AI 建议动作 tag, so that 我能人工比对两边是否一致
5. As a 售后运营人员, I want 按 AI 建议动作筛选监控列表, so that 我能快速聚出「AI 建议某动作但规则未命中」的订单做专项审查
6. As a 售后运营人员, I want 筛选与既有筛选条件组合使用且翻页稳定, so that 我的操作习惯不被打断
7. As a 售后运营人员, I want AI 建议动作为空或分析失败的行有明确的空态展示, so that 我不会把「没分析」误读为「无建议」
8. As a 运营配置人员, I want 提示词与动作词表仍由 `ai_analysis_prompt` 表维护, so that 运营侧可调提示词而不需要发版
9. As a 系统负责人, I want 国际物流监控 AI 分析的 MQ 消费、定时全量、落库、查询全部归 ehub-ai-workbench, so that AI 职责边界清晰、拓扑统一（手动 ack + DLQ）
10. As a 系统负责人, I want ehub 监控保存时发增量消息到新交换机新路由键, so that 增量分析链路与 workbench 对接
11. As a 系统负责人, I want 定时全量扫描搬到 workbench 按自己的调度执行, so that ehub 不再承担 AI 分析调度
12. As a 系统负责人, I want AI 分析新表每单仅保留最新一版、重分析覆盖, so that 表小查询快、口径唯一
13. As a 系统负责人, I want 消费失败进 DLQ 留痕不重回, so that 不反复烧百炼 token 且问题可追溯
14. As a 系统负责人, I want 发布即切换、存量整体重分析一次, so that 没有双轨期、数据口径立刻统一到新格式
15. As a 系统负责人, I want 切换稳定后删除 ehub 旧链路代码（老消费方法、分析服务、定时任务）, so that 不留双轨维护负担
16. As a 系统负责人, I want 老交换机老队列停用后不再有新消息, so that 迁移可被观测验证
17. As a 系统负责人, I want 售后命中标记同步 job 仍在 ehub 且命中计算随监控同步落库, so that 规则侧口径不因迁移漂移
18. As a 系统负责人, I want 命中标记以 JSON 快照（配置 ID + 动作 + 命中条件）落监控表, so that 命中依据可追溯、规则改动下轮同步生效
19. As a 售后运营人员, I want 网关路由切换后 /ai/afterSales 与 intIndex 列表行为不变, so that 我的页面体验不受迁移影响
20. As a 售后运营人员, I want intIndex 页面上除列表查询外的操作（流转、备注、快速退款等）继续可用, so that 迁移只动查询不动操作

## Implementation Decisions

### 动作词表与提示词

- 9 项词表为系统常量（两侧共用一份定义）：物流赔偿、物流查询（轨迹查询）、商品补发、退款、重发、重派、放行、换渠道、修改地址
- 提示词整体重写，输出保甡6 字段（Q38，对齐生产现状）：风险等级（枚举：高风险/有风险/已成功）+ 风险评估 + 进度总结 + 建议动作（改为数组，必须全部命中词表，任一越界即解析失败）+ 最新物流轨迹 + 物流公司反馈；风险判定优先级规则（已成功六条细则 / 高风险 / 有风险）从生产提示词原样继承
- 建议动作为结构化独立字段，其余 4 字段（风险评估/进度总结/最新物流轨迹/物流公司反馈）存 summary JSON；现有页面展示不回退
- 提示词存 `ai_analysis_prompt` 表（跨服务共表），运营可改；消费端保留词表硬校验（越界即解析失败）作为运营改坏的兑底；校验对象仅为建议动作数组，其余文案字段不做词表校验
- 售后配置侧 4 项动作更名对齐词表（更名不改语义）：物流商赔付→物流赔偿、快速退款→退款等；后 5 项规则侧无命中能力，正常展示不提示「无对应规则」

### workbench 侧（迁入）

- 新建 `analysis.monitor.intl-logistics` 路由键 + 队列 + DLQ，按客户画像先例接 `ai.analysis` 交换机；监听器手动 ack，业务失败 nack 不重回进 DLQ
- 分析服务迁移并重写：直连 tenant 库建只读 mapper 查分析输入（监控、订单、物流、审批售后工单、订单备注等），百炼同步调用，输出按 6 字段解析（建议动作数组独立，其余进 summary）
- 输入侧「物流公司反馈」例外走服务调用（Q41）：按 `orders.int_original_logistics_number` + `self_logistics_warehouse`/`self_logistics_settings`（tenant 库只读）组装请求，调 `ehub-logistics` 既有接口 `/warehouse/queryAfterSalesLogistics` 取物流商沟通/赔偿 message 拼接；复用 workbench 既有 `RestClient + LoadBalancerInterceptor` 模式（ehub-auth/ehub-admin 先例），不引入 openfeign。调用失败或空单号时该输入行按「无」兜底，不阻断分析（对齐旧链路 `getQueryAfterSalesLogistics` 的空串兜底行为）
- AI 监控分析新表建 tenant 库，表结构对齐 `ai_customer_profile` 纪律（控制面/数据面/失败面分离，DDL 与关键写路径见工单 00）：监控记录 ID（唯一键，覆盖式锚点）/ 冗余查询列（Q40+r2：订单号/客户订单号、客户、跟踪号、仓库、跟单员、监控状态——初始跟踪号/子状态/是否已付款/是否有售后/仓库售后单未作查询使用不冗余；展示字段不冗余）/ 数据面（风险等级、建议动作独立字段数组、summary 4 字段 JSON，仅成功覆盖）/ 失败面（run_failed + fail_type 区分 JSON 非法/词表越界/调用异常 + run_error + fail_count 连续失败熔断，失败不动数据面）/ 控制面（run_state 行级抢占：IDLE/RUNNING 单语句原子 UPDATE，后到触发幂等跳过，增量×全量并发不双跑）/ token 审计三件套；覆盖式 upsert（失败仅回写失败面，不覆盖上次成功结果）；冗余列随重分析刷新（快照口径）；失败行由下轮全量自然重试，熔断后待监控更新触发增量重启
- 定时全量扫描迁入 workbench 调度；扫描与增量共用同一分析服务
- 查询接口迁入：`/ai/afterSales` 国际物流监控查询、intIndex 列表查询（查询主表仍为监控表，保未分析/失败行空态；join 分析表取 AI 字段，按建议动作筛选可下推新表冗余列）；intIndex 页面其余操作接口留 ehub

### ehub 侧（迁出 + 命中标记）

- 发布侧改造：监控保存触发点改发 `ai.analysis` 交换机 + 新路由键；老交换机 `exchange_ai_analysis` 上该路由键的绑定与老队列停用
- 命中标记：同步 job 内计算命中售后配置，落监控表新增 JSON 列（命中配置 ID + 动作 + 命中条件快照）
- 切换稳定后删除：`AiTaskReveiver` 国际监控消费方法、旧分析服务、`AiReportTask` 对应任务；不留双轨

### 前端与网关

- ehub-web 网关为国际监控相关查询路由改指向 workbench
- intIndex 列表新增一列：售后命中动作 tag 与 AI 建议动作 tag 并排；新增「AI 建议动作」筛选；售后命中动作一期不可筛

### 边界

- 除命中标记落库与 AI 分析写新表外，无新增用户写操作；无人工标注、无统计汇总、无导出

## Testing Decisions

- **测试哲学**：只测外部行为（消息进→分析结果落库形态、HTTP 响应、JSON 快照内容），不测内部实现细节
- **接缝（S1–S4 已与用户确认）**：
  - S1 workbench 消费→分析→落库（主接缝）：完整 Spring 上下文 + MockitoBean 屏蔽数据查询 mapper + 百炼调用 mock（真实调用版本以 @Disabled 控制供手动跑）；先例 `AiCustomerProfileAnalysisServiceIntegrationTest`
  - S2 查询接口：HTTP 层外部行为断言（列表字段、动作筛选、分页组合）；响应包装遵循 web-conventions
  - S3 命中标记：同步服务方法级单测，构造配置组合（自动退款/自动售后/物流商赔付开关）断言 JSON 快照；mock 售后配置与监控数据
  - S4 发布侧/网关/前端：联调环境人工验证（消息走新队列、老队列无新消息、路由切换、页面新列与筛选）
- 重点外部行为清单：建议动作数组含任一词表外项→解析失败路径；JSON 非法→解析失败路径；失败不覆盖上次成功结果；覆盖式写入每单一条；同一单并发触发仅执行一次分析（行级抢占幂等）；连续失败熔断后不再烧 token；summary 其余 4 字段照常回传不断供；按建议动作筛选准确性；**冗余查询列与监控表当前值一致（重分析后刷新）**；命中快照与配置一致且配置改动下轮生效
- 测试不依赖内部类名/私有方法断言

## Out of Scope

- R1/R2/R3 风险分级体系、置信度打分（父需求后续阶段）
- 自动处置 Agent、按建议动作自动创建售后任务（父需求二期）
- 售后配置动作枚举扩展到 9 项（重发/重派/放行/换渠道/修改地址的规则化命中）
- 误报/漏报人工标注、一致性自动判定
- 统计汇总卡片、报表导出（xlsx）
- 新独立页面 / 新菜单入口
- AI 分析新表扩展为通用分析表；其他 AI 分析场景（采购物流、库存动销、供应商等）的迁移
- ehub 监控同步链路与售后配置本身的改造（仅加命中标记 JSON 列与发布侧换交换机）

## Further Notes

- **动作词表与配置语义映射**（实现期与配置页核对后固化）：物流赔偿←物流商赔付（`ar_logistics_compensation`）；退款←快速退款/自动退款（`auto_refund`）；商品补发/物流查询←自动售后（`auto_after_sale` + 审批模板）
- **发布依赖顺序**：workbench 新链路（队列/表/接口）先就绪 → ehub 发布侧切换 + 网关路由切换 → 存量重分析 → 观察稳定 → 删 ehub 旧代码。若发布被迫分批，按此顺序拆分窗口
- **工单分组建议**（供 to-tickets 参考）：① ehub 发布侧+命中标记；② workbench 分析链路（拓扑/服务/表/调度）；③ workbench 查询+网关+前端；④ 存量重分析与旧代码清理（依赖①②③）
- **词表硬校验与 prompt 表的关系**：词表常量在代码侧，提示词在表侧；运营改提示词不会破坏词表校验，但改词表文案需同步代码常量（spec 阶段确认校验用代码常量而非表内容）

## 业务流程图

### 总体业务流程（规则侧 × AI 侧 × 展示比对）

```mermaid
flowchart TB
    subgraph EHZ["ehub（迁出侧 + 命中标记）"]
        direction TB
        SYNC["监控同步 job<br/>（每日，仍归 ehub）"]
        CFG[("售后配置<br/>after_sales_auto_task_setting<br/>4 项动作已更名对齐")]
        HIT["计算命中售后配置"]
        MON[("监控表<br/>monitor_abnormal_international_logistics<br/>+ 命中标记 JSON 列")]
        SAVE["监控保存触发点<br/>SaveHandler"]
        PUB["发布消息<br/>ai.analysis 交换机<br/>rk: analysis.monitor.intl-logistics"]
        SYNC --> HIT
        CFG --> HIT
        HIT -->|"JSON 快照<br/>配置ID+动作+命中条件"| MON
        SAVE -->|"增量触发"| PUB
    end

    subgraph WB["ehub-ai-workbench（迁入侧）"]
        direction TB
        Q["队列 rk.queue<br/>（手动 ack）"]
        DLQ["DLQ rk.dlq<br/>（留痕不重回）"]
        FULL["定时全量扫描<br/>（workbench 调度）"]
        AN["分析服务<br/>（增量/全量共用）"]
        RO[("只读 mapper 直查 tenant 库<br/>监控/订单/物流/审批售后工单/订单备注<br/>＋物流公司反馈：调 ehub-logistics<br/>既有接口（Q41 例外）")]
        PROMPT[("ai_analysis_prompt 表<br/>运营可改")]
        BL["百炼同步调用"]
        PARSE["6 字段解析 + 词表硬校验<br/>（仅校验建议动作数组）"]
        NEW[("AI 监控分析新表<br/>tenant 库 · 每单一条覆盖式<br/>建议动作独立字段 + summary JSON")]
        Q --> AN
        FULL --> AN
        AN --> RO
        AN --> PROMPT
        AN --> BL
        BL --> PARSE
        PARSE -->|"全部命中词表"| NEW
        PARSE -->|"越界 → 解析失败<br/>仅回写状态不覆盖上次成功"| NEW
        AN -->|"业务失败 nack 不重回"| DLQ
    end

    subgraph QRY["查询与展示"]
        direction TB
        API["intIndex 列表查询 + /ai/afterSales<br/>（迁 workbench · join 监控表×分析表）"]
        GW["ehub-web 网关路由切换"]
        FE["intIndex 页面<br/>新增一列：售后命中 tag ∥ AI 建议 tag<br/>+ AI 建议动作筛选"]
        HUM(("人工比对<br/>不自动判一致"))
        API --> GW --> FE --> HUM
    end

    MON -.->|"同库 join"| API
    NEW -.->|"同库 join"| API
    PUB --> Q
```

### AI 分析链路时序（增量触发为例）

```mermaid
sequenceDiagram
    participant EH as ehub SaveHandler
    participant MQ as ai.analysis<br/>analysis.monitor.intl-logistics
    participant LS as workbench 监听器
    participant SV as 分析服务
    participant DB as tenant 库（只读）
    participant PR as ai_analysis_prompt
    participant AI as 百炼
    participant NT as AI 监控分析新表

    EH->>MQ: 监控保存 → 发增量消息
    MQ->>LS: 投递（手动 ack）
    LS->>SV: 触发分析
    SV->>DB: 查分析输入<br/>（监控/订单/物流/审批售后/备注）
    SV->>PR: 读提示词（含风险判定规则）
    SV->>AI: 同步调用
    AI-->>SV: 6 字段 JSON
    alt 建议动作数组全部命中 9 项词表
        SV->>NT: 覆盖式 upsert<br/>（建议动作独立字段，其余 4 字段入 summary）
        LS-->>MQ: ack
    else 动作越界 → 解析失败
        SV->>NT: 仅回写运行状态<br/>（不覆盖上次成功结果）
        LS-->>MQ: ack
    else 业务异常
        LS-->>MQ: nack 不重回 → DLQ 留痕
    end
```

图上要点：两条数据线各自落库、仅在前端并排人工比对（Q11）；词表校验仅作用于建议动作数组（Q38）；切换顺序按「发布依赖顺序」条目执行。
