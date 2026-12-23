# 访谈记录：百炼 Memory Store 查看（bailian-memory-store-viewer）

> 特性：在工作台前端查看百炼 Memory Store（记忆库 / 记忆文件 / 历史版本），**只读**。
> 日期：2026-12-23
> 状态：定稿（Q1–Q18；Q12-1 被 Q13 推翻）
> 关联 PRD：[bailian-memory-store-viewer-prd.md](./bailian-memory-store-viewer-prd.md)
> 编号规则：一经写出永不重排；后续修订以 `r2` 等后缀追加，不覆盖原条目。

## 访谈前置：代码库探索结论

- 后端 `agent.external.memorystore` 已有完整 API 契约（库：List / Get / Create / Update / Archive；记忆：Create / List / Get / Update / Delete；版本：List / Get / Redact），**当前零调用方**。
- `agent.external.BailianApiExecutor` 统一执行 HTTP：相对路径 `/api/v1/agentstudio/...` + Bearer 鉴权 + 工作空间域名解析（`bailian-platform.workspace-id` 优先，回退 `workspace-id`），非 2xx 抛 `BailianApiException` 子类。
- `agent.agentsession` 是同类只读透传先例：`/setting/agent/bailian/session|events|files`，参数校验 + `RawJsonResponse` 原样透传。
- 前端 `ehub-web/src/views/ai/settings/` 为「首页卡片 + 子页」结构（AI 应用 / AI 模型 / Agent 日志 / 接口日志 / 记忆管理），路由注册在 `router/components.js` + `router/index.js`，API 封装在 `src/api/agent/`。
- 现有「记忆管理」页（`settings/memory.vue`）是**另一套资源**——百炼长期记忆（`user_id` 维度，`agent.memory` 子包），不是 Memory Store。
- 平台 API 要点（官方文档）：游标分页（`next_page`，无 total）；记忆按路径排序，`path_prefix` / `depth=1`（返回 `prefixes` 子目录）；`view=basic|full`（full 单页上限 20）；版本 `view=full` 返回未擦除正文。

---

## Q1 页面落点

**问题**：Memory Store 查看页放在哪？
- A. 设置首页新增第 6 张卡片「记忆库」（`/ai/settings/memory-store`），与现有「记忆管理」并列
- B. 并入现有「记忆管理」页做 Tab 切换
- C. 放在 AI 应用（agent）详情里，作为某个 Managed Agent 的附属面板

**推荐**：A。两者是不同资源（长期记忆 vs Memory Store），并列不混淆；`agentsession` 回看也在 `/setting/agent/bailian/*` 路径族下，归属一致。

**用户回答**：A。

## Q2 工作空间范围

**问题**：展示哪些 Memory Store？
- A. 当前 yml 配置的单个工作空间（`bailian-platform.workspace-id`），`include_archived=true` 默认含已归档
- B. 只展示未归档
- C. 支持多工作空间切换

**推荐**：A。`BailianApiExecutor` 本身就绑定单工作空间，v1 不引入多工作空间切换。

**用户回答**：A。

## Q3 层级结构

**问题**：Memory Store 内部是「带路径的文件树」。列表怎么呈现？
- A. 左右布局：左侧 Memory Store 列表，右侧选中库的文件树（`depth=1` 逐层展开，`prefixes` 作为目录节点）+ 文件表格
- B. 纯平铺表格：文件全量递归列出（`depth=0`），一列路径
- C. 树形控件（el-tree）单独占一列，右侧无内容区

**推荐**：A。贴合资源本身的树形结构，也便于后续扩展查看版本。

**用户回答**：A。

## Q4 已归档库的呈现

**问题**：`archived_at` 非空的库怎么处理？
- A. 列表里显示但打「已归档」标签，不可进入文件树
- B. 完全隐藏
- C. 与未归档无差别，可正常下钻

**推荐**：A。查看语义下归档库历史仍有参考价值，但禁止下钻避免误读为活跃数据。

**用户回答**：A。

## Q5 库列表分页

**问题**：平台是游标分页（`limit` 1–100，`next_page`），无法跳页。前端怎么翻页？
- A. 「加载更多」按钮追加（游标分页无法跳页），每页 20
- B. 后端自动翻完所有页聚合成一个完整列表（不分页）
- C. 后端把游标转成页码

**推荐**：A。与平台游标模型一致，不做假页码。

**用户回答**：A。

## Q6 库列表展示字段

**问题**：`GET /memory_stores` 单次响应就含全部元数据。列表展示哪些字段？
- A. 名称、描述（超长省略+tooltip）、metadata（键值标签）、创建时间、更新时间、归档标签
- B. 只显示名称 + 更新时间，极简
- C. A + 库内记忆文件数（需对每个库额外调 `list memories`，N+1）

**推荐**：A。全部来自单次响应，无额外请求。

**用户回答**：A。

## Q7 文件树展开方式

**问题**：选中库后，目录怎么展开？
- A. 懒加载：点击目录节点时按 `path_prefix` + `depth=1` 请求下一层，`view=basic` 不含正文
- B. 进入库时一次性 `depth=0 view=basic` 拉全量路径，前端本地组树
- C. 懒加载，但目录下文件也用 `view=full` 带正文一起拉

**推荐**：A。单次请求量小，展开深层目录不会把整库内容拉下来。

**用户回答**：A。

## Q8 正文查看方式

**问题**：文件行点击后，正文（可能较大）怎么展示？
- A. 右侧抽屉，调 `GET /memories/{id}` 单条读取，展示路径 / 版本 ID / 大小 / sha256 / 时间 + 正文
- B. 表格内展开行直接显示正文
- C. 新标签页 / 弹窗全屏

**推荐**：A。单条读取是平台最轻的正文接口，不受 `view=full` 20 条上限约束。

**用户回答**：A。

## Q9 正文渲染

**问题**：记忆文件是 Agent 写的 Markdown 文本。抽屉里怎么渲染？
- A. Markdown 渲染 + 原文切换
- B. 纯文本 `<pre>` 等宽显示
- C. 只 Markdown 渲染，无原文切换

**推荐**：A。渲染后可读性高，原文切换用于核对。

**用户回答**：A。

## Q10 版本历史范围

**问题**：平台提供 `memory_versions`（列出 / 获取 / 擦除）。本次「只做查看」是否包含版本历史？
- A. 包含：抽屉内增加「历史版本」区，列出该文件的版本（created / modified / deleted，`view=basic` 不含正文），点击某版本弹层看该版本正文（未擦除时）
- B. 包含，但只列版本元数据（时间 / 操作 / sha256），不看历史正文
- C. 不包含，v1 只看当前正文，版本历史留后续

**推荐**：A。排查「记忆什么时候被改成这样」的核心诉求，只有列表 + 单版本读取，工作量可控。

**用户回答**：A。

## Q11 后端接口形态

**问题**：工作台后端对前端暴露什么形态的接口？现有先例 `agent.agentsession` 是「参数校验 + 原样透传平台 JSON」。
- A. 沿用 agentsession 模式：参数校验后原样透传平台 JSON（`data` / `next_page` / `prefixes`）
- B. 后端定义自己的 VO，把平台字段重命名成驼峰并裁剪后再返回
- C. 后端聚合：一个接口返回库 + 文件树全量

**推荐**：A。查看类透传零映射成本，契约已在 `agent.external.memorystore`。

**用户回答**：B。（**推翻推荐**：后端定义自有 VO。）

## Q12 VO 形态细节

### Q12-1 分页游标

**问题**：平台 `next_page` 是不透明字符串。VO 里怎么处理？
- A. VO 里叫 `nextPage`，字符串原样透传，前端不解析只回传
- B. 后端自己包装成 `{ page, size, total }` 假页码

**推荐**：A。游标不透明，后端不解释。

**用户回答**：B。

**修订 r2（由 Q13 推翻）**：改回 **A**——`nextPage` 不透明透传 + 前端「加载更多」。原因见 Q13：假页码无法在无状态、可水平扩展的前提下实现，且与 Q5 已定的「加载更多」冲突。

### Q12-2 VO 来源

**问题**：snake_case → camelCase 的映射，VO 怎么来？
- A. 直接以 `agent.external.memorystore` 里的 record（`MemoryStore` / `Memory` / `MemoryVersion`）作为响应体字段基础，不重复定义
- B. 在新包的 `vo` 子包里重新定义一套 VO 字段，手动拷贝映射

**推荐**：A。零映射、无漂移。

**用户回答**：B。（**推翻推荐**：新包重定义 VO，手动映射。）

## Q13 假页码语义（推翻 Q12-1）

**问题**：Q12-1 选了 B（包装成 `{ page, size, total }`）。但平台是游标分页，无法跳页、也不返回 total。假页码的语义是？
- A. 后端游标链式翻页：前端传 `page`（从 1 起），后端维护「page → cursor」映射（需缓存；重启或多实例会丢）
- B. 后端每次从第一页开始链式拉到第 N 页：无状态，但第 5 页 = 5 次平台调用
- C. 放弃假页码，退回 Q12-1 的 A：`nextPage` 不透明透传 + 前端「加载更多」

**推荐**：C。唯一与平台游标模型一致、且无状态可水平扩展的方案。

**用户回答**：C。

## Q14 接口路径与权限

### Q14-1 接口路径

**问题**：后端路径放哪？
- A. `/setting/agent/bailian/memory-stores/...`（与 agentsession 同族，前端 API 文件放 `bailianManaged*` 系列）
- B. `/setting/agent/memory-store/...`（独立路径族）

**推荐**：A。

**用户回答**：A。

### Q14-2 权限

**问题**：现有 agentsession 三个只读接口是「网关统一鉴权，不加角色限制」。本次是否同样？
- A. 网关统一鉴权，不加角色限制
- B. 加角色限制（需定角色与权限码）

**推荐**：A。与 agentsession 只读回看一致；记忆内容分级权限属 9954 管理侧。

**用户回答**：A。

## Q15 错误处理与内容格式

### Q15-1 错误处理

**问题**：平台错误（401 `InvalidApiKey` / 403 `permission_error` / 404 `not_found_error` / 429 / 5xx）前端怎么呈现？
- A. 后端透传 `BailianApiException` → 统一异常包装（含 code / message / requestId）；前端按 message 提示，404 显示「记忆库或文件不存在，可能已被删除」，不重试
- B. 后端吞掉所有异常返回空列表
- C. 前端对 429 / 5xx 自动重试

**推荐**：A。与现有百炼调用链路一致。

**用户回答**：A。

### Q15-2 非 Markdown 内容

**问题**：记忆文件没有后缀名约定，可能是任意 UTF-8 文本。
- A. 按内容智能判定：尝试 Markdown 渲染，若明显是 JSON（以 `{` 或 `[` 开头且可解析）则格式化高亮；原文切换始终可用
- B. 一律按 Markdown 渲染
- C. 一律纯文本

**推荐**：A。

**用户回答**：A。

## Q16 后端包落点

### Q16-1 包落点

**问题**：`agent` 是 Spring Modulith 模块，有 `ArchitectureTest` 守护。新代码放哪？
- A. 新建 `agent.memorystore` 子包（controller / service / vo），依赖 `agent.external.memorystore` + `BailianApiExecutor`
- B. 塞进现有 `agent.memory` 子包，加 `store/` 子目录
- C. 塞进 `agent.agentsession`，当作会话附属资源

**推荐**：A。与 `agentsession` 对称，`memory` 子包保留给长期记忆，不混。

**用户回答**：A。

### Q16-2 只读守护规则

**问题**：是否在 `ArchitectureTest` 里加「`memorystore` 子包不得调用写接口（Create / Update / Delete / Archive / Redact）」的守护规则？
- A. 加守护规则
- B. 不加，靠 code review

**推荐**：A。「只读」是本版本硬约束，用测试锁定。

**用户回答**：B。（**推翻推荐**：不加，靠 code review。）

## Q17 测试策略

**问题**：后端 `BailianApiExecutor` 走真实 HTTP；前端 Vue 2 + Element UI 无单测先例。怎么测？
- A. 后端 `service` 单测用 mock `BailianApiExecutor`，断言「构造的请求参数正确 + 响应映射到 VO 正确 + 参数校验」；Controller 不单测。前端不写单测，人工验收清单
- B. 后端 + WireMock 桩平台 HTTP，端到端测 Controller → Service → Executor
- C. 不写任何测试，只做真实凭证联调

**推荐**：A。与 agentsession 先例一致。

**用户回答**：A。

## Q18 范围边界确认

**问题**：以下是否都明确排除在本次之外？
1. 写操作（创建 / 更新 / 归档库；创建 / 更新 / 删除记忆；擦除版本）
2. 本地落库 / 镜像（不新建任何表，全部实时透传）
3. 搜索（不做正文全文检索、不做文件名模糊搜索，平台仅支持 `path_prefix`）
4. 文件树自动刷新（不做轮询 / WebSocket，手动刷新按钮）
5. 多工作空间切换（Q2 已定单工作空间）
6. 与 9953 / 9954 / 9955 的关系：本特性是纯查看工具，不承担账号绑定、记忆条目干预清理、自动写入
7. 现有「记忆管理」页（长期记忆，`user_id` 维度）不动
8. 前端路由权限 / 菜单配置：沿用现有 `/ai/settings/*` 路由注册方式，不加新菜单权限码

- A. 全部确认排除
- B. 有需要纳入或调整的项

**推荐**：A。

**用户回答**：A。

---

## 决策汇总（供 PRD 引用）

| 编号 | 决策 | 备注 |
|---|---|---|
| Q1 | 设置首页新增「记忆库」卡片 + 子页 | 与「记忆管理」并列 |
| Q2 | 单工作空间，默认含已归档 | `include_archived=true` |
| Q3 | 左右布局：库列表 + 文件树 + 文件表格 | `depth=1` 逐层 |
| Q4 | 已归档库显示标签、禁止下钻 | — |
| Q5 | 「加载更多」游标分页，每页 20 | — |
| Q6 | 库列表展示全部元数据 | 不做文件数（避免 N+1） |
| Q7 | 目录懒加载 `path_prefix` + `depth=1` + `view=basic` | — |
| Q8 | 抽屉单条读取正文 + 元信息 | `GET /memories/{id}` |
| Q9 | Markdown 渲染 + 原文切换 | — |
| Q10 | 含版本历史：列表（basic）+ 单版本正文（未擦除时） | — |
| Q11 | 后端定义自有 VO | 推翻推荐 |
| Q12-1 | r2：`nextPage` 不透明透传 | 原 B 被 Q13 推翻 |
| Q12-2 | 新包 `vo` 子包重定义 VO，手动映射 | 推翻推荐 |
| Q13 | 放弃假页码，退回不透明游标 | 推翻 Q12-1 |
| Q14-1 | `/setting/agent/bailian/memory-stores` | — |
| Q14-2 | 网关统一鉴权，不加角色 | — |
| Q15-1 | 透传统一异常，404 友好提示，不重试 | — |
| Q15-2 | 内容智能判定：Markdown / JSON 高亮 / 原文 | — |
| Q16-1 | 新建 `agent.memorystore` 子包 | — |
| Q16-2 | 不加 ArchitectureTest 守护规则 | 推翻推荐 |
| Q17 | service mock 单测 + 前端人工验收 | — |
| Q18 | 八项边界全部排除 | — |
