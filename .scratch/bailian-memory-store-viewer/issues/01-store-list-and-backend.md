# 01: 记忆库列表——后端只读接口 + 前端入口与列表

**What to build:** 运营在 AI 设置首页看到新的「记忆库」卡片，点击进入子页，左栏立即加载当前工作空间下的记忆库列表（含已归档，打「已归档」标签），列表底部「加载更多」可追加下一页，末页按钮消失。已归档库可见但不可下钻（点击给轻提示，不加载右栏）。本票同时把后端**全部 5 个只读接口**与 VO 契约一次做完——它们共享同一 Service 接缝与同一组 VO，后续 02–04 只接前端、不再改 Service。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent → 已完成（2026-12-23；后端 `MemoryStoreQueryServiceTest` 14/14、`ModulithTest` 通过；前端静态复核通过，未跑编译）

## 范围

**后端**（spec §E）：
- `agent` 模块内新建 `memorystore` 子包（`controller` / `service` / `vo`），带 `package-info.java`；在 `agent` 父包 `package-info` 的包结构图登记，`external/package-info` 补一句调用方说明。现有 `agent.memory`（长期记忆）子包不动。
- 5 个 GET 接口，前缀 `/setting/agent/bailian/memory-stores`，网关统一鉴权、不加角色：
  1. 列库：`includeArchived`（默认 true）/ `limit` / `page` → `{ data: MemoryStoreVO[], nextPage }`
  2. 列文件：`/{storeId}/memories`，`pathPrefix` / `depth` / `limit` / `page`，**无 `view` 入参**（Service 内写死 `basic`）→ `{ data: MemoryVO[], prefixes, nextPage }`
  3. 取文件：`/{storeId}/memories/{memoryId}` → `MemoryVO`（含 `content`）
  4. 列版本：`/{storeId}/memory_versions`，`memoryId` / `limit` / `page` → `{ data: MemoryVersionVO[], nextPage }`
  5. 取版本：`/{storeId}/memory_versions/{versionId}` → `MemoryVersionVO`
- VO（camelCase，`null` 原样不填默认）：`MemoryStoreVO` / `MemoryVO` / `MemoryVersionVO` + 分页壳 `{ data, nextPage, prefixes? }`；映射内联在 Service 的 private 方法，不抽 Mapper 类。
- 参数校验走 `ApiAssert`（`PARAM_ERROR`）：ID 非空（trim）；`limit` 空或 1–100；`depth` 空或 0/1；`pathPrefix` 非空时须以 `/` 开头（**不**自动补尾 `/`）。
- 只读约束：Service 只引用 `List*` / `Get*` 请求类型，**禁止**引用 `Create*` / `Update*` / `Delete*` / `Archive*` / `Redact*`。不加 ArchitectureTest 守护（Q16-2）。
- 错误：`BailianApiException` 子类经统一异常包装返回 `{ code, message, requestId }`，不吞、不重试。
- 不落库、不缓存。

**前端**（spec §A / §B）：
- AI 设置首页新增第 6 张卡片「记忆库」，描述明确写「托管 Agent 的 Memory Store」以与「记忆管理」区分；路由 `/ai/settings/memory-store`，按现有 `router/components.js` + `router/index.js` 方式注册，不加菜单权限码。
- `src/api/agent/` 新增 API 封装（按 `bailianManagedSession.js` 风格，网关前缀 `/api/ai`），本票只需接通接口 1，但 5 个函数可一次定义。
- 子页骨架：返回按钮、左右两栏布局；左栏库列表，右栏本票留空态「请选择记忆库」。
- 列表请求固定 `includeArchived=true`、`limit=20`；字段：名称、描述（省略 + tooltip）、`metadata` 键值标签（空不渲染）、创建时间、更新时间、「已归档」标签。
- 「加载更多」：`nextPage` 非空才显示，原样回传；末页消失；重载清空游标。
- 已归档库点击 → 轻提示「已归档的记忆库不可查看内容」，不发右栏请求。
- 加载中 loading 态；请求失败按 `message` 提示。

## 决策溯源

- Q1 入口卡片 + 子页；Q2 单工作空间、默认含已归档；Q4 已归档禁止下钻
- Q5 加载更多游标分页；Q6 全部元数据、不做文件数（N+1）
- Q11 / Q12-2 后端自有 VO；Q12-1 r2 / Q13 `nextPage` 不透明透传
- Q14-1 路径前缀；Q14-2 网关统一鉴权
- Q15-1 错误透传
- Q16-1 新建 `agent.memorystore`；Q16-2 不加守护
- Q17 service mock 单测 + 前端人工验收
- Q18-7 长期记忆页不动；Q18-8 不加权限码
- PRD 补充决策：`view` 后端固定 basic
- spec §E 接口表 / VO 契约 / 校验规则；Seam 确认：`MemoryStoreQueryService` 单一接缝

## 约束

- Controller 薄透传，不写业务逻辑；Controller → Service 分层
- Service 构造器注入；参数校验只走 `ApiAssert`（受 `ArchitectureTest` 规则 12 约束，禁止手写 `new ApiException`）
- `agent` 模块 `allowedDependencies = {core, config}`，新子包不得引入新模块依赖
- 接口 2 **不**暴露 `view` 入参；接口 4 本票只做后端（前端由 04 接）
- 前端复用现有 `fetch` 封装与 Element UI 组件风格，不引入新依赖

## Acceptance criteria

**后端单测（`MemoryStoreQueryServiceTest`，mock `BailianApiExecutor`，沿用 `AgentSessionQueryServiceTest` 结构）**
- [ ] 列库：`includeArchived` 缺省 → `queryParams` 含 `include_archived=true`；显式 `false` 透传；`limit` / `page` 透传；`nextPage` 原样进 VO
- [ ] 列库映射：`archivedAt` 为空 / 非空两种；`metadata` 空对象与多键
- [ ] 列文件：`pathPrefix` / `depth` / `limit` / `page` 透传；**`view` 恒为 `basic`**；`prefixes` 进 VO；`nextPage` 为 null 时 VO 为 null
- [ ] 取文件：`storeId` / `memoryId` trim 后拼入 `url()`；`content` 原样；`contentSizeBytes` 为 null 不炸
- [ ] 列版本：`memoryId` 透传；未传时不带该参数；`operation` / `redactedAt` 映射
- [ ] 取版本：`versionId` 拼入 `url()`；`redactedAt` 非空且 `content` 为 null 的映射
- [ ] 校验：空 `storeId` / `memoryId` / `versionId`、`limit` 0 / 101、`depth` 2、`pathPrefix` 不以 `/` 开头 → `PARAM_ERROR` 且 `verify(executor, never())`

**前端人工验收**
- [ ] 设置首页出现「记忆库」卡片，与「记忆管理」并存互不影响；点击进入子页；返回按钮回设置首页
- [ ] 左栏加载 20 条；点「加载更多」追加；末页按钮消失
- [ ] 已归档库显示标签；点击给提示且右栏无请求
- [ ] 描述超长省略可悬停看全文；`metadata` 空时不占位
- [ ] 加载中显示 loading；接口失败按 message 提示

**真实凭证**
- [ ] 工作台配置的工作空间与百炼控制台所见库 / 归档状态一致
- [ ] 百炼侧删除某库后刷新 → 404 友好提示
