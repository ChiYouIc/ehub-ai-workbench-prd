# PRD: 百炼 Memory Store 查看（bailian-memory-store-viewer）

版本: v1.0
日期: 2026-12-23
状态: draft
访谈记录: [`bailian-memory-store-viewer-interview.md`](./bailian-memory-store-viewer-interview.md)（Q1–Q18，本文以 Qn 溯源；Q12-1 经 Q13 修订为 r2）
上游 API 文档: [百炼 Memory Store API](https://docs.bailian.console.aliyun.com/zh/model-studio/memory-store-api)
关联（不承担）: [`.scratch/memory-management/spec.md`](../.scratch/memory-management/spec.md)（9953 / 9954 / 9955，管理侧能力归该 spec）

---

## Problem Statement

托管 Agent（Managed Agent）在运行过程中会把长期经验写进百炼 **Memory Store**（记忆库）——一个带路径的文件树，由 Agent 通过文件工具读写，内容跨会话保留。随着「一人一分身」「业务记忆提取」等场景逐步落地，Memory Store 会成为个人 Agent 与业务 Agent 的数据底座。

但目前工作台对 Memory Store **完全不可见**：

- 运营 / 开发想知道「Agent 到底记住了什么」「某条记忆是什么时候被改成这样的」，只能登录百炼控制台逐个点开，或者用 curl 手工调平台 API。
- 工作台后端 `agent.external.memorystore` 已经有完整的 API 契约（库 / 记忆 / 版本），但**零调用方**——契约只停留在类型定义。
- 现有「记忆管理」页看的是**另一套资源**（百炼长期记忆，`user_id` 维度），与 Memory Store 不是一回事，运营容易混淆。
- 当 Agent 行为异常（例如给出了过时或错误的业务结论）时，没有一条在工作台内「打开对应记忆文件 → 看历史版本 → 定位是哪次修改引入的」的排查路径。

## Solution

在工作台 **AI 设置**下新增「记忆库」子页，提供 Memory Store 的**只读浏览器**：

1. **左侧**：当前工作空间的 Memory Store 列表（含已归档，打标签、禁止下钻），「加载更多」游标翻页。
2. **右侧**：选中库的文件树——目录懒加载逐层展开，文件以表格呈现（路径 / 大小 / 当前版本 / 更新时间）。
3. **抽屉**：点击文件查看元信息（路径 / 版本 ID / 大小 / sha256 / 时间）与正文（Markdown 渲染 + 原文切换；JSON 自动格式化）。
4. **历史版本**：抽屉内列出该文件的全部版本（created / modified / deleted），点击某一版本查看当时的正文（已擦除的版本只显示元信息）。

后端新增 `agent.memorystore` 子包，把已有的 `agent.external.memorystore` 契约接到 `BailianApiExecutor`，**只调用读取类接口**（list / get），不暴露任何写能力；响应映射为工作台自有 VO 返回前端。不落库、不缓存、不做同步镜像。

```mermaid
flowchart LR
    subgraph 前端 ehub-web
        S[AI 设置首页<br/>新增「记忆库」卡片] --> L[左侧：库列表<br/>加载更多]
        L --> T[右侧：文件树<br/>目录懒加载]
        T --> D[抽屉：文件详情<br/>Markdown / 原文]
        D --> V[历史版本列表<br/>单版本正文]
    end
    L --> A1[GET memory-stores]
    T --> A2[GET memory-stores/{id}/memories]
    D --> A3[GET memory-stores/{id}/memories/{memId}]
    V --> A4[GET memory-stores/{id}/memory_versions]
    V --> A5[GET memory-stores/{id}/memory_versions/{verId}]
    subgraph 工作台 agent.memorystore
        A1 --> E[BailianApiExecutor]
        A2 --> E
        A3 --> E
        A4 --> E
        A5 --> E
    end
    E --> B[(百炼 AgentStudio<br/>/api/v1/agentstudio/memory_stores)]
```

## User Stories

1. 作为**运营人员**，我想在 AI 设置里直接打开「记忆库」页面，以便不用登录百炼控制台就能看到 Agent 记住了什么。（Q1）
2. 作为**运营人员**，我想看到当前工作空间下所有 Memory Store（含已归档）及其名称、描述、metadata、时间，以便快速定位要看的库。（Q2、Q4、Q6）
3. 作为**运营人员**，我想在列表底部点「加载更多」而不是跳页，以便在不知道总数的情况下也能逐页浏览。（Q5）
4. 作为**运营人员**，我想逐层展开库内目录、看到当前层的文件和子目录，以便在大库里不会被一次性铺满全量文件。（Q3、Q7）
5. 作为**运营人员**，我想点击文件在抽屉里看到渲染后的 Markdown 正文，以便像读文档一样读记忆。（Q8、Q9）
6. 作为**运营人员**，我想在抽屉里切到「原文」，以便核对 Agent 实际写入的原始文本（含标记符号）。（Q9）
7. 作为**运营人员**，我想看到文件的当前版本 ID、大小、sha256 和更新时间，以便判断这条记忆是否最近被改过。（Q8）
8. 作为**运营人员**，我想看到文件的修改历史（何时创建、何时修改、何时删除），以便追溯「记忆什么时候变成了现在这样」。（Q10）
9. 作为**运营人员**，我想点开某个历史版本看当时的正文，以便对比修改前后差异。（Q10）
10. 作为**运营人员**，遇到记忆文件其实是 JSON 的时候，我想看到格式化高亮而不是一团 Markdown 乱码，以便读懂结构化记忆。（Q15-2）
11. 作为**运营人员**，当库或文件在百炼侧已被删除时，我想看到明确提示而不是空白页，以便知道该去平台确认而非反复刷新。（Q15-1）
12. 作为**运营人员**，我想已归档的库仍出现在列表里但标明「已归档」且不能点进去，以便区分活跃数据与历史库。（Q4）
13. 作为**开发人员**，我想后端把平台 snake_case 字段映射为工作台 VO（camelCase、裁剪无关字段），以便前端不直接依赖百炼原始契约、平台字段变动时只改一处。（Q11、Q12-2）
14. 作为**开发人员**，我想分页游标对前端是不透明字符串、由前端原样回传，以便后端无状态、可水平扩展。（Q12-1 r2、Q13）
15. 作为**开发人员**，我想新子包与现有长期记忆子包隔离、与托管会话回看子包对称，以便架构边界清晰。（Q16-1）

## Implementation Decisions

### 前端落点与信息架构（Q1、Q3、Q4）

- **入口**：`AI 设置`首页新增第 6 张卡片「记忆库」，路由 `/ai/settings/memory-store`，与现有「记忆管理」（长期记忆）**并列**，卡片描述明确写「查看托管 Agent 的 Memory Store（记忆库）文件」以示区分。
- **布局**：左右两栏。左栏 Memory Store 列表；右栏选中库的目录树 + 当前层文件表格。
- **目录展开**：懒加载。点击目录节点 → 以该目录为 `path_prefix`、`depth=1`、`view=basic` 请求下一层；响应里的 `prefixes` 作为子目录节点，`data` 作为当前层文件。
- **已归档库**：`archivedAt` 非空的库正常显示并打「已归档」标签，**不可点击进入文件树**。
- **刷新**：右栏提供手动刷新按钮，重新请求当前展开路径；不做轮询 / WebSocket。

### 库列表（Q2、Q5、Q6）

- 请求参数固定 `include_archived=true`，`limit=20`。
- 展示字段：名称、描述（超长省略 + tooltip）、`metadata`（键值标签，空则不显示）、创建时间、更新时间、归档标签。
- **不做**库内文件数（避免对每个库额外请求造成 N+1）。
- 翻页：「加载更多」按钮，把上次响应的 `nextPage` 原样回传；`nextPage` 为空即末页。

### 文件表格与抽屉（Q7、Q8、Q9、Q15-2）

- 文件表格列：路径（面包屑式相对当前目录）、大小（人类可读字节）、当前版本 ID（等宽缩写 + tooltip）、更新时间。
- 点击文件行 → 右侧抽屉：
  1. 顶部元信息：完整路径、`memoryVersionId`、`contentSizeBytes`、`contentSha256`、创建 / 更新时间。
  2. 正文区：**复用**现有 `views/ai/components/MarkdownRenderer.vue`（markdown-it）渲染；工具栏「渲染 / 原文」切换，原文用等宽 `<pre>`。
  3. 内容判定：正文以 `{` 或 `[` 开头且 `JSON.parse` 成功 → 视为 JSON，默认进入格式化高亮视图（仍可切原文）；否则默认 Markdown 渲染。
- 正文来源：单条读取 `GET /memories/{id}`，**不**依赖列表接口的 `view=full`。

### 历史版本（Q10）

- 抽屉内「历史版本」区：以当前 `memoryId` 过滤列出版本（`view=basic`，按平台默认创建时间倒序），每行显示 `operation`（创建 / 修改 / 删除 标签）、时间、`contentSha256` 缩写。
- 点击某版本 → 弹层（或抽屉内二级视图）读取该版本正文；`redactedAt` 非空（已擦除）时只显示「正文已擦除」+ 元信息，不发正文请求。
- 版本列表同样游标分页，「加载更多」。

### 后端接口（Q11、Q12、Q13、Q14）

**包落点**（Q16-1）：`agent` 模块内新建 `memorystore` 子包（`controller` / `service` / `vo`），与 `agentsession` 对称；依赖 `agent.external.memorystore` 的请求契约与 `BailianApiExecutor`。现有 `agent.memory`（长期记忆）子包**不动**。

**路径与鉴权**（Q14）：统一前缀 `/setting/agent/bailian/memory-stores`（网关前缀 `/api/ai`）；网关统一鉴权，**不加角色限制**（记忆内容分级权限属 9954）。

| 接口 | 方法 | 路径（前缀后） | 入参 | 出参 |
|---|---|---|---|---|
| 列出记忆库 | GET | `` | `limit`、`page`（游标）、`includeArchived`（默认 true） | `data[]`、`nextPage` |
| 列出记忆文件 | GET | `/{storeId}/memories` | `pathPrefix`、`depth`、`view`（固定 basic，不开放 full）、`limit`、`page` | `data[]`、`prefixes[]`、`nextPage` |
| 获取记忆文件 | GET | `/{storeId}/memories/{memoryId}` | — | 单个记忆 VO（含正文） |
| 列出记忆版本 | GET | `/{storeId}/memory_versions` | `memoryId`（可选）、`limit`、`page` | `data[]`、`nextPage` |
| 获取记忆版本 | GET | `/{storeId}/memory_versions/{versionId}` | — | 单个版本 VO（含正文，已擦除时无正文） |

**VO 契约**（Q11、Q12-2）：在 `memorystore` 子包的 `vo` 下定义 `MemoryStoreVO` / `MemoryVO` / `MemoryVersionVO`，字段为 camelCase（`contentSha256` / `memoryVersionId` / `archivedAt` 等），由 service 从 `external.memorystore` 的 record 手动映射；**不**把平台 record 直接暴露给前端。分页响应统一 `{ data, nextPage, prefixes? }`，`nextPage` 为**不透明字符串**原样透传（Q12-1 r2、Q13）。

**参数校验**：
- `storeId` / `memoryId` / `versionId` 非空；
- `limit` 空则走平台默认，非空时 1–100；
- `depth` 只允许 0 / 1；`view` 后端**固定写死 basic**，不接受前端传 full（避免绕过 20 条上限拉整库正文）。

**只读约束**：service 只允许引用 `ListMemoryStoresRequest` / `GetMemoryStoreRequest` / `ListMemoriesRequest` / `GetMemoryRequest` / `ListMemoryVersionsRequest` / `GetMemoryVersionRequest`；**禁止**引用 Create / Update / Delete / Archive / Redact 任何请求类型。按 Q16-2 **不加** ArchitectureTest 守护规则，靠 code review 把关。

**错误处理**（Q15-1）：`BailianApiException` 子类经工作台统一异常包装返回（含 `code` / `message` / `requestId`）；前端按 message 提示，404 映射为「记忆库或文件不存在，可能已被删除」，**不做**自动重试。

**不落库、不缓存**：所有数据实时透传；不新建表、不写 Redis、不做本地镜像。

### 与其它特性的关系（Q18）

- 本特性是**纯查看工具**。账号 ↔ 记忆空间绑定（9953）、记忆条目干预与清理（9954）、自动抽取写入（9955）均不在本 PRD；后续若做管理侧能力，在本页面上扩展写接口并回补 spec。
- 现有「记忆管理」页（`/ai/settings/memory`，长期记忆）**保持不动**，两页并存。

## Testing Decisions

**后端**（Q17）：`memorystore.service` 单测，mock `BailianApiExecutor`：
- 请求构造：`includeArchived` / `limit` / `page` / `pathPrefix` / `depth` / `view=basic` 正确传入对应 `Request`；`view` 永远不为 full。
- 响应映射：平台 record → VO 字段逐一正确（含 `null` 字段、空 `metadata`、`archivedAt` 为空）。
- 参数校验：空 ID、`limit` 越界、非法 `depth` 抛 `PARAM_ERROR`。
- Controller 不单测（薄透传）。

**前端**：不写单测（仓库无前端单测先例），以人工验收清单为准：
1. 设置首页出现「记忆库」卡片，点击进入，与「记忆管理」卡片并存且互不影响。
2. 左栏列表加载 20 条，点「加载更多」追加；末页按钮消失。
3. 已归档库显示标签且点击无响应。
4. 选中库 → 右栏展示根层目录与文件；点目录逐层展开；刷新按钮重新加载当前层。
5. 点文件 → 抽屉展示元信息 + Markdown 正文；切原文显示等宽文本。
6. 构造一个 JSON 记忆文件 → 默认格式化高亮。
7. 抽屉历史版本列表展示操作类型与时间；点版本看正文；已擦除版本显示提示。
8. 手工删除百炼侧某文件后刷新 → 友好 404 提示。
9. 真实凭证全链路：工作台配置的工作空间与百炼控制台所见库 / 文件一致。

**先例**：`AgentSessionQueryService` 的参数校验与 `ApiAssert` 用法、`BailianApiExecutor` 的 RestClient 测试模式、前端 `bailianManagedSession.js` 的 API 封装风格。

## Out of Scope

- **写操作**：创建 / 更新 / 归档 Memory Store；创建 / 更新 / 删除 Memory；擦除 Memory Version。（Q18-1）
- **本地落库 / 镜像 / 缓存**：不新建任何表，不做同步任务。（Q18-2）
- **搜索**：正文全文检索、文件名模糊搜索（平台仅支持 `path_prefix`）。（Q18-3）
- **自动刷新**：轮询、WebSocket 推送。（Q18-4）
- **多工作空间切换**：固定 `bailian-platform.workspace-id` 对应的单工作空间。（Q2、Q18-5）
- **9953 / 9954 / 9955 的能力**：账号绑定、记忆条目干预清理、自动抽取写入、分级权限。（Q18-6）
- **现有「记忆管理」页（长期记忆）改造**。（Q18-7）
- **新菜单权限码 / 路由级权限**：沿用现有 `/ai/settings/*` 注册方式。（Q18-8）
- **ArchitectureTest 只读守护规则**（Q16-2）。
- **后端聚合接口**（一次返回库 + 全量文件树）。（Q11）

## Further Notes

### 已知限制

- **游标分页不可跳页**：前端只能顺序「加载更多」；这是平台模型决定的，Q13 已明确接受。
- **`view=basic` 列表不含正文**：文件表格里不显示正文摘要，必须点开抽屉；这是为避免整库正文下载的刻意取舍（Q7）。
- **版本列表默认全库范围**：平台 `memory_versions` 不传 `memory_id` 时返回整库版本；本 PRD 固定传当前文件 `memoryId`，不做「整库时间线」视图。
- **已归档库不可下钻**是产品决策而非平台限制（平台归档库仍可读）；若后续需要查看归档库内容，放开 Q4 即可。

### 对上游 spec 的影响

`.scratch/memory-management/spec.md` 阻塞项 2「百炼是否提供记忆条目的列举 / 删除 / 分类 API」——本 PRD 落地后可给出实测结论：Memory Store **有**完整的列举 / 删除 API（契约已在 `agent.external.memorystore`）；spec 据此判断 9954 是否需要自建索引镜像。但需注意：**Memory Store ≠ 百炼记忆库（`memory_library`）**，后者才是 9955 挂载写入的目标，两者是不同资源，spec 需分别明确（参见 `managed-work-order-analysis-prd.md` Further Notes）。

### 后续版本候选

- 写能力（在 Q16-2 不加守护的前提下，需先补 ArchitectureTest 规则再开放写）
- 整库版本时间线视图
- 记忆文件内容 diff（两版本对比）
- 多工作空间切换（需 `BailianApiExecutor` 支持按请求覆盖 workspace）
- 归档库内容查看

### 术语建议（待入 GLOSSARY）

| 术语 | 定义 | 避免 |
|---|---|---|
| **记忆库（Memory Store）** | 百炼托管 Agent 的持久化挂载资源，内部为带路径的文件树，ID 格式 `memstore_xxx`；与「百炼记忆库（`memory_library`）」「长期记忆」是三套不同资源 | 记忆空间（spec 旧词，指向 `memoryId`）、记忆管理页（那是长期记忆） |
| **记忆文件（Memory）** | Memory Store 内的一个文件，ID 格式 `mem_xxx`，有路径与当前版本 | 记忆条目（那是 9954 的抽取单元） |
| **记忆版本（Memory Version）** | 记忆文件的一次快照，ID 格式 `memver_xxx`，由 created / modified / deleted 操作产生，可被擦除 | 历史记录 |
