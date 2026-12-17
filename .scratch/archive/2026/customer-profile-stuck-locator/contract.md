# 契约（前后端 / 跨工单并行声明）

**Status:** 生效中（与 spec、工单同源；本文件是并行开发的**声明桥梁**）
**关联 spec:** `./spec.md`（同目录；2026-12-17 随 spec/工单/PRD 整体归档至 `.scratch/archive/2026/customer-profile-stuck-locator/`）
**适用范围:** 01–09 全部工单，尤其供 02–09 并行开发时对齐
**冻结原则:** 字段名、类型、枚举值、路径一经确认**不再变更**；确需变更由维护者先改本文件、再同步工单，各工单不得自行改名。

> 本文件**不写实现细节**（不写 SQL 全文、不写方法体），只钉死「并行方必须一致的声明」。实现口径以 spec 为准。

---

## 0. 工程路径与落点

> 本节为**工程环境声明**，不属于可冻结字段，仅保证 01–09 各工单引用的是同一套真实仓库路径。路径变更先改本节、再同步工单与 spec。

| 端 | 仓库路径 | 关键落点 |
|---|---|---|
| 后端 | `C:\Users\22595\etailerhub-workspace\ehub-dev\ehub-ai-workbench` | 新模块包 `com.etailerhub.ehub.ai.workbench.analysis.stuckpoint`；DDL `doc/sql/ai_customer_stuck_point.sql`；tenant 只读实体/Mapper 落 `external/tenant` |
| 前端 | `C:\Users\22595\etailerhub-workspace\ehub-web` | 画像页 `src/views/ai/expert/customerProfile/`（`fulfillment.vue` + `index.vue`）；新增 API `src/api/agent/stuckPoint.js` |
| PRD/Spec | `C:\Users\22595\etailerhub-workspace\ehub-ai-workbench-prd` | PRD、spec、工单、contract 同目录：`.scratch/archive/2026/customer-profile-stuck-locator/`（2026-12-17 归档；解冻时整个目录移回 `.scratch/customer-profile-stuck-locator/`，PRD 回 `plans/`） |

- 后端为单 Maven 工程（`src/main/java` + `src/main/resources`，`pom.xml`）；前端为独立 Vue 工程，API 统一 `import fetch from 'utils/fetch'`。
- 后端独立子模块包名 **`analysis.stuckpoint`**，与 `analysis.customerprofile` / `analysis.intllogistics` 同层，**不并入画像包**；分层 `controller` / `service` / `schedule` / `mq` / `entity` / `mapper` / `vo` / `enums`。

---

## 1. 全局响应包装

沿用工程既有 web 统一约定（`core/web`）：

| 形态 | 结构 | 适用 |
|---|---|---|
| 分页 | `TablePageResponse<T>` = `{ code:int(0=成功), total:long, data:List<T> }` | 卡点列表 |
| 详情/单对象 | `ApiResponse.success(data)` / `SuccessResponse<T>` = `{ code:int(0=成功), data:T }` | 卡点详情、分析触发回执 |
| 失败 | `FailedResponse`（`code != 0` + `message`） | 参数错误、不存在等 |

前端 `src/api/agent/stuckPoint.js` 直接 `import fetch from 'utils/fetch'`，**不做二次拆包**（工程 interceptor 已返回 `response.data`，即拿到的就是 `{code,total,data}` / `{code,data}`）。

## 2. HTTP 接口清单（三个）

| # | 方法 | 路径 | 入参 | 出参（`data`） | 工单 |
|---|---|---|---|---|---|
| A | `GET` | `/api/ai/customer/stuck-point/page` | query: `page`,`size`,`riskLevel`,`customerId`,`timeBegin`,`timeEnd` | `TablePageResponse<StuckPointPageVo>` | 08 |
| B | `GET` | `/api/ai/customer/stuck-point/{customerId}` | path: `customerId` | `StuckPointDetailVo` | 08 |
| C | `POST` | `/api/ai/customer/stuck-point/analyze` | body: `{ "customerIds": [1,2] }`（空/缺省 = 最近一天业务日窗口全量） | `AnalyzeAcceptedVo` 或复用既有 `BatchAnalysisResultVo`（同构） | 07 |

> 接口 C **无异步回执、无消息 ID**：MQ 消息体只承载 `customerId`（见 §1 约定）。前端触发后**只显示「分析中」**，由用户**手动刷新**拉取最新结论（对齐 spec「重新分析刷新：手动刷新按钮，不轮询」）。因此接口 C 回执**不含** messageId，也不返回任何分析结论。

**约定**

- 三个路径同前缀 `/api/ai/customer/stuck-point`，Controller `@RequestMapping("/customer/stuck-point")`，网关前缀 `/api/ai`（与既有 `customerProfile.js` 的 `/api/ai/customer/profile/*` 对齐）；前端调用带 `/api/ai/customer/stuck-point/...`。
- **HTTP 方法为 POST 的 A/B/C 之外**，列表为 GET、详情为 GET（与画像域 `customerProfile.js` 一致）。
- 入参校验失败 → `FailedResponse`（`PARAM_ERROR`），不抛裸异常。
- **权限**：三个接口均限内部运营/管理，沿用工程既有权限注解形态。
- 排序：列表默认 `upd_time DESC`（最近分析在前）。
- 分页：`page` 默认 1、`size` 默认 20、上限 50（沿用工程 `PageQuery.SIZE_MAX`）。
- **参数命名映射**：接口 A 的 `timeBegin`/`timeEnd` 即 spec「接口」节所述 `timeRange` 的具体化（各为可选 `yyyy-MM-dd`，按 `upd_time` 判定）；工程既有画像分页参数即采用 `xxxBegin/xxxEnd` 成对形态，故在此固定。
- 接口 C 的 `customerIds` 语义 = spec 的「默认取最近一天业务日窗口」；**空列表/缺省**按该窗口取候选，**非空**按给定 ID 逐个发 MQ。

## 3. Java VO / Param 声明（后端并行锚点，类名与字段**冻结**）

> 放在 `analysis.stuckpoint.vo`。08 负责 A/B 两个 VO 与 `StuckOverviewVo`/`StuckTimelineVo`；07 负责 `AnalyzeParam` + 回执（优先复用既有 `BatchAnalysisResultVo`，必要时才新增 `AnalyzeAcceptedVo`）。

### 3.1 `StuckPointPageParam`（列表查询参数，接口 A）

```java
@Getter @Setter
public class StuckPointPageParam {
    private Integer page   = 1;
    private Integer size   = 20;              // 上限 50
    private String  riskLevel;                // HIGH / MEDIUM / LOW / NONE
    private Integer customerId;               // 精确筛选（保留兼容）
    private String  customerName;             // 客户名前缀模糊筛选：like 'xxx%'，命中 idx_name（2026-11-06 需求方要求，v1 主入口）
    private String  timeBegin;                // yyyy-MM-dd，含当日 00:00（筛 upd_time）
    private String  timeEnd;                  // yyyy-MM-dd，含当日 23:59:59（筛 upd_time）
    private String  sortField  = "updTime";   // 白名单校验
    private String  sortOrder  = "desc";      // asc/desc
}
```

> **2026-11-06 变更**：需求方要求列表「客户」搜索改用**客户名**检索（原为 `customerId` 精确），故 §3.1 增补 `customerName`
> 前缀模糊筛选（`like 'xxx%'`，走 `idx_name(customer_name)`；`customer_name` 冗余列源头为 `customer.username`，随分析落库）。
> `customerId` 保留为可选精确筛选，不移除。

### 3.2 `StuckPointPageVo`（接口 A 行）

```java
@Getter @Setter
public class StuckPointPageVo {
    private Integer customerId;
    private String  riskLevel;       // HIGH / MEDIUM / LOW / NONE
    // —— 展示字段（直查 customer / customer_extend 组装，不冗余入库）——
    private String  username;        // 直查 customer
    private String  nickname;        // 直查 customer（2026-11-06 需求方要求，对齐转化列表）
    private Integer tag;             // 直查 customer_extend：0默认/1老用户/2新用户/3潜在用户/4流失用户（2026-11-06 需求方要求）
    private LocalDateTime updTime;      // 本次计算时间（列表时间筛选依据）
    private Integer runFailed;
    private String  runError;
}
```

> **2026-11-06 变更**：需求方要求列表「客户」列以**用户名 + 昵称 + 用户 tag** 替代原先的 ID 展示，故 `StuckPointPageVo`
> 增补 `nickname` 与 `tag` 两个直查展示字段（对齐来源为转化列表 `CustomerProfileVo` 的 `username`/`nickname`/`tag`）。
> 装配复用同域既有 `CustomerProfileQueryService.fillTags` 的批量补齐模式（单次 `in` 查询，按 customerId 映射回填），禁止逐条查库。
> 原「v1 仅 username」口径以本条为准；2026-11-05 移除的其余展示字段（付款/耗时/订单数等）不受本次变更影响。

### 3.3 `StuckPointDetailVo`（接口 B）

```java
@Getter @Setter
public class StuckPointDetailVo {
    private Integer customerId;
    private String  riskLevel;
    // —— ① 客户信息（DB 直查，非 LLM 产出）——
    private String username;
    private String name;
    private String level;
    private String stores;
    private String engagedTime;      // Dropshipping 经验（枚举文案）
    private String weeklyAdBudget;   // 周广告预算（枚举文案）
    private String orderVolume;      // 月订单量（枚举文案）
    private String niche;            // 细分市场
    private LocalDateTime lastLoginTime;
    private LocalDateTime regTime;
    private String regRegion;
    // —— ② 概览（LLM summary，按付款/履约两段分开）——
    private List<StuckOverviewVo> paymentOverviews;     // 付款异常概览（客户已付款但采购未响应/超时）
    private List<StuckOverviewVo> fulfillmentOverviews; // 履约异常概览（采购已下单但未付款/超时）
    // —— ③ 线索速读（LLM summary）——
    private String reading;
    // —— 审计 / 控制面 ——
    private Integer runFailed;
    private String  runError;
    private String  runState;        // IDLE / RUNNING
    private LocalDateTime analyzeTime;
    private String  model;
    private Long    inputToken;
    private Long    outputToken;
}
```

### 3.4 `StuckOverviewVo`（`summary.overviews` 元素，接口 B）

```java
@Getter @Setter
public class StuckOverviewVo {
    private String factor;   // 因子名（简短中文，非空）
    private String detail;   // 量化/关键事实
    private String reason;   // 成因（可选，可空）
}
```

> **`StuckOverviewVo` 仅 `StuckPointDetailVo` 使用，作为其内部类定义（不再独立文件）。`paymentOverviews` / `fulfillmentOverviews` 均使用该结构（2026-11-06 需求方决策拆段）。**

### 3.5 `AnalyzeParam` + `AnalyzeAcceptedVo`（接口 C）

```java
@Getter @Setter
public class AnalyzeParam {
    private List<Integer> customerIds = new ArrayList<>(); // 空 = 最近一天业务日窗口全量
}

/**
 * 回执：仅表示「已受理 / 被拒」，不含 messageId、不含任何分析结论。
 * 前端语义 = 提示分析中，等用户手动刷新后读详情/列表最新结论。
 */
@Getter @Setter
public class AnalyzeAcceptedVo {
    private int accepted;                 // 已受理（已发 MQ）客户数
    private int rejected;                 // 被拒绝（超限/参数非法/客户不存在）客户数
    private String  message;              // 人读说明（如「已受理 3 个客户，分析中；2 个超出单批上限未受理」）
}
```

> 实现取向：**对齐工程既有 `BatchAnalysisResultVo`**（`record BatchAnalysisResultVo(int success, Map<Integer,String> failures)` + `total()`）——直接用它的同构形态，不另造 `rejectedIds` 字段。真正的「超单批上限」由入参校验在受理前拒绝（`PARAM_ERROR`），不进入这个回执结构。因此本工单把 `AnalyzeAcceptedVo` **降级为可选**：优先复用既有 `BatchAnalysisResultVo`，仅在其表达力不足时新增（字段再以本节为准）。

## 4. 枚举锁定表（跨前后端）

| 枚举 | 取值（库/接口） | 中文（LLM/UI） | 语义 |
|---|---|---|---|
| `riskLevel` | `HIGH` / `MEDIUM` / `LOW` / `NONE` | 高 / 中 / 低 / 无 | LLM 履约风险等级 |
| `runState` | `IDLE` / `RUNNING` | — | 行级抢占 |
| 触发来源 | `SCHEDULE` / `MANUAL` | — | **仅记录在服务端日志/执行记录**（不进 MQ 消息体，见 §1） |
| 命中信号 | `A` / `B` / `AB` | — | **消费端按来源表重算**（不进 MQ 消息体），仅用于日志与观测，**不落库、不出接口** |

**前后端 UI 约定**：列表不做「异常类型」列（`stuck_types` 已废弃，按需求方 2026-11-05 决策删除，候选口径仅在服务端区分，不展示、不筛选）；`riskLevel` 用中文着色（高=红 / 中=橙 / 低=黄 / 无=灰），后端**只回英文枚举**，不做中文化（与画像域 `leadQuality` 的 UI 映射方式一致）。

## 5. `summary`(json) 结构契约

后端存储与对外输出**同构**，禁止在查询侧重组：

```json
{
  "paymentOverviews":    [ { "factor": "付款超时主因", "detail": "超30min未下单: 5 单", "reason": "换采多·业务付款慢" } ],
  "fulfillmentOverviews": [ { "factor": "POD定制·业务购缓", "detail": "超30min未付款占比: 86%, 样本 43 单", "reason": "换采多·业务付款慢" } ],
  "reading": "简短线索速读（≤300 字，采购端视角）"
}
```

- **概览按两段分开输出**（2026-11-06 需求方决策）：`paymentOverviews` = 付款异常概览（客户已付款但采购未响应/超时，见 GLOSSARY「付款异常」）；`fulfillmentOverviews` = 履约异常概览（采购已下单但未付款/超时，见 GLOSSARY「履约异常」）。原单 `overviews` 字段**废弃**。
- 条数：**各段 0–5 条**（0 条 = 该段无卡点，回空数组）；单段越界 v1 **不裁剪、不补足**，如实回传并在解析告警中记录条数。
- `summary` 为 `null` / 解析失败 → 详情的 `paymentOverviews`、`fulfillmentOverviews` 回 `[]`、`reading` 回 `null`，**不阻断接口**（仅告警）。
- `riskLevel` 仍为**客户级**总评（单列 `risk_level`），不随分段拆分。

## 6. 对并行开发的强制约束

1. **不得新增第二处字段命名**：VO 字段、枚举值、接口路径一律以本文件为准；`02`–`07` 工单中若出现与本文件不一致的表述，以本文件为准。
2. **`riskLevel` 映射唯一来源**：`analysis.stuckpoint.enums.RiskLevelEnum`（01 提供），04 解析与 08 查询展示都引用它，禁止各自 `switch`。
3. **`riskLevel` 映射唯一来源**：`analysis.stuckpoint.enums.RiskLevelEnum`（01 提供），04 解析与 08 查询展示都引用它，禁止各自 `switch`。`stuckType`/`stuckTypes` 已废弃（2026-11-05 需求方决策），不再落库、不出接口、不做筛选。
4. **DDL 唯一来源**：`doc/sql/ai_customer_stuck_point.sql`；05/08 复用同表定义，不另建表、不改列名。
5. **MQ 消息体唯一来源**：01 的 `StuckPointMessage` record（**仅 `customerId`**）；06 消费、07 投递共用。`source`/`bizDate`/命中信号一律**不进消息体**（由消费端推导/重算，仅用于日志）。
6. **接口 A/B 出参唯一来源**：08 的 VO；09 前端按本文件 §3 绑定，**不新增后端未声明的字段**。
7. **09 前端不得自行推理业务口径**：列表展示字段由接口直出，前端不做后端口径计算（如耗时、是否超时），只按 §4 做枚举→UI 映射。
8. **提示词文案归属（system / user prompt）**：`system prompt` 与 `user prompt` 的**具体文案由需求方（用户）本人编写**，实现方**不产出、不代写、不生成提示词内容**。实现方仅负责：
   - 预留提示词读取 / 拼装入口（方法签名 + 常量 / 占位位 + `TODO`，标注「提示词待需求方提供」）；
   - 落库 `input_text`（即 user prompt 原文）与审计字段（`model` / `input_token` / `output_token`）；
   - 解析 LLM 返回。
   `03` 的 `input_text`（user prompt 正文）与 `04` 的 system prompt / user prompt 拼装均适用本条；提示词暂缺时走失败面降级（`run_failed` / `run_error`），不阻塞编译与联调。
