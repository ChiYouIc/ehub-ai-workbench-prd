# Spec: 百炼 Memory Store 查看（bailian-memory-store-viewer）

Status: ready-for-agent
PRD: [plans/bailian-memory-store-viewer-prd.md (v1.0)](../../plans/bailian-memory-store-viewer-prd.md)
访谈记录: [plans/bailian-memory-store-viewer-interview.md](../../plans/bailian-memory-store-viewer-interview.md)（Q1–Q18；Q12-1 经 Q13 修订为 r2）
上游 API: [百炼 Memory Store API](https://docs.bailian.console.aliyun.com/zh/model-studio/memory-store-api)
关联 spec（不承担）: [../memory-management/spec.md](../memory-management/spec.md)（9953 / 9954 / 9955，`needs-info`）
Created: 2026-12-23
Workspace: ehub-ai-workbench（后端实现）/ ehub-web（前端实现）/ ehub-ai-workbench-prd（本 spec）
Seam 确认: 2026-12-23 用户确认——后端唯一接缝 = `MemoryStoreQueryService`（mock `BailianApiExecutor`）；VO 映射内联 Service

术语依据：仓库根 [GLOSSARY.md](../../GLOSSARY.md) 与 [CONTEXT.md](../../CONTEXT.md)。本文引入三个待登记术语（见 Further Notes）：**记忆库（Memory Store）**、**记忆文件（Memory）**、**记忆版本（Memory Version）**。

工单（2026-12-23 拆分，tracer-bullet 垂直切片；02 / 03 可并行）：
- [01 记忆库列表——后端只读接口 + 前端入口与列表](issues/01-store-list-and-backend.md) — 无阻塞（后端 5 接口 + VO 一次做完）
- [02 文件树——目录懒加载与文件表格](issues/02-file-tree.md) — 阻塞于 01
- [03 记忆文件抽屉——元信息与正文渲染](issues/03-memory-drawer.md) — 阻塞于 01
- [04 历史版本——列表与单版本正文](issues/04-memory-versions.md) — 阻塞于 03
- [05 术语登记与文档收口](issues/05-glossary-and-docs.md) — 阻塞于 04

```mermaid
flowchart LR
    T01[01 库列表 + 后端接口] --> T02[02 文件树]
    T01 --> T03[03 文件抽屉]
    T03 --> T04[04 历史版本]
    T04 --> T05[05 术语登记]
```

---

## Problem Statement

托管 Agent（Managed Agent）在运行中会把长期经验写进百炼 **Memory Store**——一个带路径的文件树，由 Agent 通过文件工具读写，内容跨会话保留。随着「一人一分身」「业务记忆提取」逐步落地，Memory Store 正成为个人 Agent 与业务 Agent 的数据底座。

但工作台对它**完全不可见**：

- 运营 / 开发想知道「Agent 到底记住了什么」「这条记忆什么时候被改成这样」，只能登百炼控制台逐个点开，或 curl 手调平台 API。
- 工作台后端 `agent.external.memorystore` 已有完整 API 契约（库 / 记忆 / 版本），却**零调用方**。
- 现有「记忆管理」页看的是**另一套资源**（百炼长期记忆，`user_id` 维度），运营容易混淆。
- Agent 行为异常（给出过时或错误结论）时，没有「打开记忆文件 → 看历史版本 → 定位哪次修改引入」的排查路径。

## Solution

在 AI 设置下新增「记忆库」子页，提供 Memory Store 的**只读浏览器**：

1. 左栏：当前工作空间的记忆库列表（含已归档，打标签、禁止下钻），「加载更多」游标翻页。
2. 右栏：选中库的文件树——目录懒加载逐层展开，当前层文件以表格呈现。
3. 抽屉：点击记忆文件查看元信息与正文（Markdown 渲染 / 原文切换 / JSON 格式化）。
4. 历史版本：抽屉内列出该文件的版本（created / modified / deleted），点开某版本看当时正文（已擦除只显示元信息）。

后端在 `agent` 模块内新建 `memorystore` 子包，把已有契约接到 `BailianApiExecutor`，**只调用读取类接口**（list / get），不暴露任何写能力；响应映射为工作台自有 VO。不落库、不缓存、不做同步镜像。

```mermaid
sequenceDiagram
    participant U as 运营
    participant W as ehub-web 记忆库页
    participant C as MemoryStoreController
    participant S as MemoryStoreQueryService
    participant E as BailianApiExecutor
    participant B as 百炼 AgentStudio

    U->>W: 打开「记忆库」
    W->>C: GET memory-stores?includeArchived=true&limit=20
    C->>S: listStores(...)
    S->>E: execute(ListMemoryStoresRequest)
    E->>B: GET /api/v1/agentstudio/memory_stores
    B-->>E: data[] / next_page
    E-->>S: ListMemoryStoresResponse
    S-->>C: { data: MemoryStoreVO[], nextPage }
    C-->>W: 200
    U->>W: 点「加载更多」
    W->>C: GET memory-stores?page=<上次 nextPage>
    Note over W,C: nextPage 不透明原样回传
    U->>W: 选中库
    W->>C: GET memory-stores/{id}/memories?depth=1
    S->>E: execute(ListMemoriesRequest{depth=1, view=basic})
    B-->>E: data[] / prefixes[]
    U->>W: 点目录 /notes/
    W->>C: GET .../memories?pathPrefix=/notes/&depth=1
    U->>W: 点文件
    W->>C: GET .../memories/{memId}
    S->>E: execute(GetMemoryRequest)
    B-->>E: 记忆对象（含 content）
    U->>W: 抽屉「历史版本」
    W->>C: GET .../memory_versions?memoryId=mem_xxx
    S->>E: execute(ListMemoryVersionsRequest{memoryId})
    U->>W: 点某版本
    W->>C: GET .../memory_versions/{verId}
    S->>E: execute(GetMemoryVersionRequest)
    B-->>E: 版本对象（未擦除时含 content）
```

## User Stories

### 入口与导航

1. 作为运营人员，我想在 AI 设置首页看到「记忆库」卡片，以便知道工作台已经提供了这个能力。（Q1）
2. 作为运营人员，我想卡片描述明确写「托管 Agent 的 Memory Store」，以便与旁边「记忆管理」（长期记忆）区分。（Q1、Q18-7）
3. 作为运营人员，我想两个记忆页面并存互不影响，以便继续用旧页管长期记忆、用新页看 Memory Store。（Q18-7）
4. 作为运营人员，我想页面有返回设置首页的按钮，以便与其它设置子页导航一致。（沿用现有子页惯例）

### 记忆库列表

5. 作为运营人员，我想打开页面就看到当前工作空间下的记忆库列表，以便不用先选任何条件。（Q2）
6. 作为运营人员，我想列表包含已归档的库并打「已归档」标签，以便看到历史库而不误认为是活跃数据。（Q2、Q4）
7. 作为运营人员，我想已归档库点击后无响应（或有轻提示），以便不会被引导进一个已不再变化的文件树。（Q4）
8. 作为运营人员，我想看到每个库的名称、描述、metadata 键值、创建时间、更新时间，以便判断是不是我要找的库。（Q6）
9. 作为运营人员，我想描述过长时省略并可悬停看全文，以便列表不被撑乱。（Q6）
10. 作为运营人员，我想 metadata 为空时不显示空的标签区，以免占位。（Q6）
11. 作为运营人员，我想列表底部有「加载更多」按钮，以便在不知道总数的情况下继续浏览。（Q5）
12. 作为运营人员，我想到末页时「加载更多」消失，以便知道已经看完了。（Q5）
13. 作为运营人员，我想切换页签或刷新页面后回到第一页，以便总是从最新库开始看。（Q5）

### 文件树与文件表格

14. 作为运营人员，我想选中库后右栏显示根层的目录与文件，以便对库结构有第一印象。（Q3）
15. 作为运营人员，我想点击目录节点才加载下一层，以便大库不会被一次性铺满。（Q7）
16. 作为运营人员，我想目录展开状态在当前页面内保留，以便来回点看时不丢失上下文。（Q7）
17. 作为运营人员，我想文件表格显示相对当前目录的路径、大小、当前版本 ID 缩写、更新时间，以便快速扫描。（Q8）
18. 作为运营人员，我想文件大小以人类可读字节显示，以便不用心算字节数。（Q8）
19. 作为运营人员，我想版本 ID 与 sha256 用等宽字体并缩写、悬停看全，以便既不撑宽表格又能复制核对。（Q8）
20. 作为运营人员，我想右栏有刷新按钮重新请求当前展开路径，以便 Agent 刚写入后能看到最新内容。（Q18-4）
21. 作为运营人员，我想当前层为空时显示「此目录下暂无文件」，以便区分「空」与「加载失败」。（Q15-1）

### 记忆文件抽屉

22. 作为运营人员，我想点击文件行打开右侧抽屉，以便不离开列表上下文。（Q8）
23. 作为运营人员，我想抽屉顶部显示完整路径、当前版本 ID、字节数、sha256、创建 / 更新时间，以便核对这条记忆的身份与新鲜度。（Q8）
24. 作为运营人员，我想正文默认按 Markdown 渲染，以便像读文档一样读 Agent 写的记忆。（Q9）
25. 作为运营人员，我想一键切到「原文」等宽视图，以便核对 Agent 实际写入的原始标记。（Q9）
26. 作为运营人员，我想正文是 JSON 时默认看到格式化高亮，以便读懂结构化记忆。（Q15-2）
27. 作为运营人员，我想 JSON 视图也能切原文，以便复制原始字符串。（Q15-2）
28. 作为运营人员，我想正文很长时抽屉内滚动，以便元信息始终可见。（Q8）
29. 作为运营人员，我想正文为空字符串时显示「（空文件）」，以便与加载失败区分。（Q15-1）

### 历史版本

30. 作为运营人员，我想抽屉里有「历史版本」区列出该文件全部版本，以便追溯记忆的演变。（Q10）
31. 作为运营人员，我想每个版本行显示操作类型（创建 / 修改 / 删除）标签、时间、sha256 缩写，以便一眼看出哪次是关键修改。（Q10）
32. 作为运营人员，我想版本按时间倒序排列，以便最近的修改在最上面。（Q10）
33. 作为运营人员，我想点击某版本看到当时的正文，以便对比修改前后。（Q10）
34. 作为运营人员，我想已擦除的版本显示「正文已擦除」并保留时间与 sha256，以便知道有这次修改但内容不可恢复。（Q10）
35. 作为运营人员，我想版本列表也能「加载更多」，以便修改次数很多的文件不会被截断。（Q10）

### 错误与边界

36. 作为运营人员，遇到库或文件在百炼侧已被删除时，我想看到「记忆库或文件不存在，可能已被删除」，以便知道该去平台确认而不是反复刷新。（Q15-1）
37. 作为运营人员，遇到鉴权失败（API Key 失效 / 无权限）时，我想看到后端返回的明确错误消息与 requestId，以便把信息转给开发排查。（Q15-1）
38. 作为运营人员，遇到平台限流或 5xx 时，我想看到错误提示但不被自动重试刷屏，以便手动决定何时重试。（Q15-1）
39. 作为运营人员，我想加载中显示 loading 态，以便区分「慢」与「空」。（Q15-1）

### 开发与架构

40. 作为开发人员，我想后端把平台 snake_case 字段映射为工作台 camelCase VO，以便前端不直接依赖百炼原始契约。（Q11、Q12-2）
41. 作为开发人员，我想分页游标对前端是不透明字符串由前端原样回传，以便后端无状态、可水平扩展。（Q12-1 r2、Q13）
42. 作为开发人员，我想新子包与长期记忆子包隔离、与托管会话回看子包对称，以便架构边界清晰。（Q16-1）
43. 作为开发人员，我想 `view` 参数在后端固定为 basic 不开放 full，以便前端无法绕过平台 20 条上限拉整库正文。（PRD 补充决策）
44. 作为开发人员，我想参数校验统一走 `ApiAssert`，以便符合仓库既有架构规则并返回一致的错误码。（ArchitectureTest 规则 12）
45. 作为开发人员，我想新包带 `package-info.java` 并在父包 `package-info` 的包结构图里登记，以便符合工作台架构约定。
46. 作为开发人员，我想 Controller 保持薄透传不写业务逻辑，以便 Service 接缝可以独立测试。

## Implementation Decisions

### A. 前端落点与信息架构（Q1、Q3、Q4）

- **入口**：AI 设置首页新增第 6 张卡片「记忆库」，路由 `/ai/settings/memory-store`；与「记忆管理」并列。路由按现有方式注册（`router/components.js` 懒加载常量 + `router/index.js` 路径项），**不加**新菜单权限码（Q18-8）。
- **API 封装**：在 `src/api/agent/` 新增一个文件，按 `bailianManagedSession.js` 风格封装 5 个 GET；网关前缀 `/api/ai`。
- **布局**：左右两栏。左栏记忆库列表（固定宽度，可滚动）；右栏 = 目录树（窄列）+ 当前层文件表格（主区）。
- **目录懒加载**：点击目录节点 → 请求 `pathPrefix=<该目录>`、`depth=1`、`view=basic`；响应 `prefixes` 生成子目录节点，`data` 为当前层文件。展开状态存组件本地状态，切换库时重置。
- **已归档库**：`archivedAt` 非空 → 显示「已归档」标签，点击不触发右栏加载，给轻提示「已归档的记忆库不可查看内容」。
- **刷新**：右栏工具栏「刷新」按钮，按当前展开路径重新请求；不做轮询 / WebSocket（Q18-4）。

### B. 记忆库列表（Q2、Q5、Q6）

- 请求固定 `includeArchived=true`、`limit=20`；`page` 为上次响应 `nextPage`，首次不传。
- 字段：`name`、`description`（超长省略 + tooltip）、`metadata`（键值标签，空对象不渲染）、`createdAt`、`updatedAt`、`archivedAt`（非空显示标签）。
- **不做**库内文件数（避免 N+1）。
- 「加载更多」：`nextPage` 非空才显示；点击追加到列表；切换筛选 / 重载时清空游标。

### C. 文件表格与抽屉（Q7、Q8、Q9、Q15-2）

- 文件表格列：路径（相对当前目录，目录节点用 `prefixes` 另行渲染为树节点）、`contentSizeBytes`（人类可读）、`memoryVersionId`（等宽缩写 + tooltip）、`updatedAt`。
- 抽屉：
  1. 元信息区：完整 `path`、`memoryVersionId`、`contentSizeBytes`、`contentSha256`、`createdAt`、`updatedAt`。
  2. 正文区：**复用**现有 `views/ai/components/MarkdownRenderer.vue`（markdown-it）；工具栏「渲染 / 原文」切换，原文为等宽 `<pre>`。
  3. 内容判定：`content.trimStart()` 以 `{` 或 `[` 开头且 `JSON.parse` 成功 → 默认进入 JSON 格式化视图（`JSON.stringify(obj, null, 2)` 等宽 + 轻量高亮）；否则默认 Markdown 渲染。判定仅决定**默认视图**，用户始终可切。
- 正文来源：单条读取 `GET .../memories/{memoryId}`；**不**使用列表接口 `view=full`。

### D. 历史版本（Q10）

- 抽屉「历史版本」区：固定传 `memoryId` = 当前文件 ID，`view=basic`，`limit=20`，按平台默认倒序。
- 行：`operation` 标签（`created` 创建 / `modified` 修改 / `deleted` 删除，用不同 tag 颜色）、`createdAt`、`contentSha256` 缩写。
- 点击版本 → 抽屉内二级视图（返回回到文件详情）读取单版本；`redactedAt` 非空 → 只显示「正文已擦除」+ 元信息，**不发**单版本正文请求。
- 版本列表「加载更多」同库列表。

### E. 后端包与接口（Q11、Q12、Q13、Q14、Q16-1）

**包落点**：`agent` 模块内新建 `memorystore` 子包，结构 `controller` / `service` / `vo`，带 `package-info.java`；在 `agent` 父包 `package-info.java` 的包结构图与 `external/package-info.java` 的说明中登记（后者已有 `memorystore/` 条目，只需补「调用方 = `agent.memorystore`」）。现有 `agent.memory`（长期记忆）子包**不动**。

**Spring Modulith 边界**：`agent` 模块 `allowedDependencies = {"core", "config"}`，新子包只依赖 `agent.external`（同模块内）与 `core`（`ApiAssert` / `ErrorCodeEnum`），不引入新模块依赖。

**路径与鉴权**（Q14）：前缀 `/setting/agent/bailian/memory-stores`；网关统一鉴权，不加角色限制。

| # | 方法 | 路径（前缀后） | 入参（query） | 出参 |
|---|---|---|---|---|
| 1 | GET | `` | `includeArchived`（Boolean，默认 true）、`limit`（1–100，空走平台默认）、`page`（游标） | `MemoryStorePageVO { data: MemoryStoreVO[], nextPage }` |
| 2 | GET | `/{storeId}/memories` | `pathPrefix`、`depth`（0/1，空走平台默认 0）、`limit`、`page`；**无 `view` 入参** | `MemoryPageVO { data: MemoryVO[], prefixes: string[], nextPage }` |
| 3 | GET | `/{storeId}/memories/{memoryId}` | — | `MemoryVO`（含 `content`） |
| 4 | GET | `/{storeId}/memory_versions` | `memoryId`（可选）、`limit`、`page` | `MemoryVersionPageVO { data: MemoryVersionVO[], nextPage }` |
| 5 | GET | `/{storeId}/memory_versions/{versionId}` | — | `MemoryVersionVO`（未擦除时含 `content`） |

**VO 契约**（Q11、Q12-2）：在 `vo` 子包定义：

```json
// MemoryStoreVO
{ "id", "type", "name", "description", "metadata": {string: string}, "archivedAt", "createdAt", "updatedAt" }
// MemoryVO
{ "id", "type", "memoryStoreId", "path", "content", "contentSha256", "contentSizeBytes", "memoryVersionId", "createdAt", "updatedAt" }
// MemoryVersionVO
{ "id", "type", "memoryStoreId", "memoryId", "operation", "path", "content", "contentSha256", "contentSizeBytes", "redactedAt", "createdAt" }
// 分页壳
{ "data": [...], "nextPage": string | null, "prefixes"?: string[] }
```

映射由 Service 内联的 private 方法完成（seam 确认：不抽独立 Mapper 类）；`null` 字段原样为 `null`，**不**填默认值、**不**裁剪字段。

**参数校验**（走 `ApiAssert`，错误码 `PARAM_ERROR`）：
- `storeId` / `memoryId` / `versionId` 非空（trim 后）；
- `limit` 空或 1–100；
- `depth` 空或 `0` / `1`；
- `pathPrefix` 非空时必须以 `/` 开头（平台要求以 `/` 开头和结尾；**不**在后端自动补尾 `/`，由前端传规范值，避免静默改语义）。

**只读约束**：Service 只允许引用 `ListMemoryStoresRequest` / `GetMemoryStoreRequest` / `ListMemoriesRequest` / `GetMemoryRequest` / `ListMemoryVersionsRequest` / `GetMemoryVersionRequest`；**禁止**引用 `Create*` / `Update*` / `Delete*` / `Archive*` / `Redact*`。`view` 在 Service 内**写死 `basic`**（接口 2 不接受 `view` 入参）。按 Q16-2 **不加** ArchitectureTest 守护规则，靠 code review。

**错误处理**（Q15-1）：`BailianApiException` 子类（401 / 403 / 404 / 429 / 5xx）经工作台统一异常包装返回 `{ code, message, requestId }`；前端按 `message` 提示，`httpStatus = 404` 映射为「记忆库或文件不存在，可能已被删除」；不自动重试。

**不落库、不缓存**：无新表、无 Redis、无本地镜像；`ai_api_log`（若现有接口日志拦截覆盖 `/setting/**`）自然记录请求轨迹，不额外处理。

### F. 与其它特性的关系（Q18）

- 本特性是**纯查看工具**。账号 ↔ 记忆空间绑定（9953）、记忆条目干预与清理（9954）、自动抽取写入（9955）不在本 spec。
- 现有「记忆管理」页（`/ai/settings/memory`，长期记忆）保持不动。

## Testing Decisions

### 好测试的标准

只测**外部可观察行为**：给定 Service 方法的入参 → 断言 (a) 交给 `BailianApiExecutor` 的 `BailianRequest` 的 `url()` 与 `queryParams()`；(b) 返回 VO 的字段值；(c) 非法入参抛 `ApiException` 且 `executor` **未被调用**。不测 private 映射方法的调用次数、不测 Controller、不测 JSON 序列化细节。

### 唯一接缝

`MemoryStoreQueryService`，以 `BailianApiExecutor` 为 mock 边界。Controller 是薄透传、前端无单测先例（Q17），均不设接缝。

### 测试模块与用例

`agent.memorystore.service.MemoryStoreQueryServiceTest`（JUnit 5 + Mockito，与 `AgentSessionQueryServiceTest` 同款）：

| 组 | 用例 |
|---|---|
| 列库 | `includeArchived` 缺省 → `queryParams` 含 `include_archived=true`；显式 `false` → 透传；`limit` / `page` 透传；`nextPage` 原样进 VO；`archivedAt` 为空 / 非空两种映射；`metadata` 空对象与多键映射 |
| 列文件 | `pathPrefix` / `depth` / `limit` / `page` 透传；**`view` 恒为 `basic`**（即使调用方试图传 full 也无入口）；`prefixes` 进 VO；`nextPage` 为 null 时 VO 为 null |
| 取文件 | `storeId` / `memoryId` trim 后拼入 `url()`；`content` 原样；`contentSizeBytes` 为 null 时不炸 |
| 列版本 | `memoryId` 透传；未传 `memoryId` 时不带该参数；`operation` / `redactedAt` 映射 |
| 取版本 | `versionId` 拼入 `url()`；`redactedAt` 非空且 `content` 为 null 的映射 |
| 校验 | 空 `storeId` / `memoryId` / `versionId` → `PARAM_ERROR` 且 `verify(executor, never())`；`limit` 0 / 101 → `PARAM_ERROR`；`depth` 2 → `PARAM_ERROR`；`pathPrefix` 不以 `/` 开头 → `PARAM_ERROR` |

**先例**：
- `agent.agentsession.service.AgentSessionQueryServiceTest`——`mock(BailianApiExecutor.class)` + `ArgumentCaptor<BailianRequest>` 断言 `url()` / `queryParams()`，本测试直接沿用其结构。
- `core.web.ApiAssert` 的 `PARAM_ERROR` 断言模式（`ApiException` 类型断言）。

**不在本 spec 验收范围**：`ArchitectureTest` / `AnalysisArchTest` 的存量违规（与 managed-work-order-analysis 同口径）；新代码只需不**新增**违规（规则 12 `ApiException` 只能由 `ApiAssert` 构造会自然覆盖）。

### 前端验收（人工清单，Q17）

1. 设置首页出现「记忆库」卡片，与「记忆管理」并存；点击进入子页。
2. 左栏加载 20 条；「加载更多」追加；末页按钮消失。
3. 已归档库显示标签、点击给提示、不加载右栏。
4. 选中库 → 右栏根层目录 + 文件；点目录逐层展开；刷新按钮重载当前层；空目录显示空态。
5. 点文件 → 抽屉元信息 + Markdown 正文；切原文为等宽文本。
6. 构造 JSON 记忆文件 → 默认格式化高亮，可切原文。
7. 抽屉「历史版本」显示操作标签 + 时间；点版本看正文；已擦除版本显示提示。
8. 百炼侧删除文件后刷新 → 404 友好提示。
9. 真实凭证全链路：工作台配置的工作空间与百炼控制台所见库 / 文件一致。

## Out of Scope

- **写操作**：创建 / 更新 / 归档记忆库；创建 / 更新 / 删除记忆文件；擦除记忆版本。（Q18-1）
- **本地落库 / 镜像 / 缓存**：不新建任何表，不做同步任务。（Q18-2）
- **搜索**：正文全文检索、文件名模糊搜索（平台仅支持 `path_prefix`）。（Q18-3）
- **自动刷新**：轮询、WebSocket。（Q18-4）
- **多工作空间切换**：固定 `bailian-platform.workspace-id` 单工作空间。（Q2、Q18-5）
- **9953 / 9954 / 9955 能力**：账号绑定、记忆条目干预清理、自动抽取写入、记忆内容分级权限。（Q18-6）
- **现有「记忆管理」页改造**。（Q18-7）
- **新菜单权限码 / 路由级权限**。（Q18-8）
- **ArchitectureTest 只读守护规则**。（Q16-2）
- **后端聚合接口**（一次返回库 + 全量文件树）。（Q11）
- **整库版本时间线视图**（不传 `memoryId` 的全库版本）。
- **归档库内容查看**（Q4 产品决策，非平台限制）。
- **两版本 diff 对比**。

## Further Notes

### 已知限制

- **游标分页不可跳页**：只能顺序「加载更多」，平台模型决定（Q13 接受）。
- **列表 `view=basic` 不含正文**：文件表格无正文摘要，必须点开抽屉（Q7 刻意取舍）。
- **`pathPrefix` 尾部 `/`**：平台要求以 `/` 开头**和结尾**；后端不自动补，前端目录节点必须传 `prefixes` 原值（平台返回的 prefix 已含尾 `/`）。
- **`limit` 上限因 view 而异**：平台 `basic` 1–100、`full` 1–20；本 spec 固定 basic，后端只校验 1–100。

### 对上游 spec 的影响

`.scratch/memory-management/spec.md` 阻塞项 2「百炼是否提供记忆条目的列举 / 删除 / 分类 API」——本 spec 落地后可给出实测结论：Memory Store **有**完整的列举 / 删除 API（契约已在 `agent.external.memorystore`）。但需注意 **Memory Store ≠ 百炼记忆库（`memory_library`）**，后者才是 9955 挂载写入的目标；spec 需分别明确（参见 `managed-work-order-analysis-prd.md` Further Notes）。

### 术语登记（待入 GLOSSARY）

| 术语 | 定义 | 避免 |
|---|---|---|
| **记忆库（Memory Store）** | 百炼托管 Agent 的持久化挂载资源，内部为带路径的文件树，ID 格式 `memstore_xxx`；与「百炼记忆库（`memory_library`）」「长期记忆」是三套不同资源 | 记忆空间（spec 旧词，指向 `memoryId`）、记忆管理页（那是长期记忆） |
| **记忆文件（Memory）** | 记忆库内的一个文件，ID 格式 `mem_xxx`，有路径与当前版本 | 记忆条目（那是 9954 的抽取单元） |
| **记忆版本（Memory Version）** | 记忆文件的一次快照，ID 格式 `memver_xxx`，由 created / modified / deleted 操作产生，可被擦除 | 历史记录 |

### 实现顺序建议

1. 后端：`vo` → `service`（含单测）→ `controller` → `package-info` 登记。
2. 前端：API 封装 → 路由与卡片 → 列表（含加载更多）→ 文件树 → 抽屉 → 历史版本。
3. 真实凭证联调 → 人工验收清单逐项勾选。

### 后续版本候选

- 写能力（需先补 ArchitectureTest 只读守护再开放）
- 整库版本时间线
- 两版本 diff
- 多工作空间切换（需 `BailianApiExecutor` 支持按请求覆盖 workspace）
- 归档库内容查看
