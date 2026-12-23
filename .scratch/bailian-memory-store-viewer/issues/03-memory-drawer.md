# 03: 记忆文件抽屉——元信息与正文渲染

**What to build:** 运营点击任一记忆文件行，右侧抽屉打开，顶部显示完整路径、当前版本 ID、字节数、sha256、创建 / 更新时间；正文区默认按 Markdown 渲染，工具栏可切「原文」等宽视图；若正文是 JSON（以 `{` 或 `[` 开头且可解析），默认进入格式化高亮视图，仍可切原文。正文来自单条读取接口，不依赖列表接口的 `view=full`。

**Blocked by:** 01 记忆库列表——后端只读接口 + 前端入口与列表

**Status:** ready-for-agent → 代码完成（2026-12-23），**待用户人工验收**（未跑编译、未起 dev server；agent 自测：模板编译 0 错误 + 62 条断言通过。抽屉宽度 52%；`formatSize` 小文件显示 `N B（N 字节）` 可按需调整）

## 范围

**前端**（spec §C）：
- 文件行点击 → 右侧抽屉；抽屉打开时调接口 3（单条读取）取含 `content` 的 `MemoryVO`。
- 元信息区：`path`（完整）、`memoryVersionId`、`contentSizeBytes`、`contentSha256`（等宽缩写 + tooltip 显全）、`createdAt`、`updatedAt`。
- 正文区：**复用**现有 `views/ai/components/MarkdownRenderer.vue`（markdown-it）渲染；工具栏「渲染 / 原文」切换，原文为等宽 `<pre>`，保留原始标记与换行。
- 内容判定：`content.trimStart()` 以 `{` 或 `[` 开头且 `JSON.parse` 成功 → 默认 JSON 视图（`JSON.stringify(obj, null, 2)` 等宽 + 轻量高亮，可自绘或用现有能力）；否则默认 Markdown。判定只决定默认视图，用户始终可切。
- `content` 为空字符串 → 显示「（空文件）」；`contentSizeBytes` 为 null 不报错。
- 正文过长抽屉内滚动，元信息区保持可见。
- 关闭抽屉 / 切换文件时取消或忽略过期响应（请求序号守卫，沿用 `memory.vue` 的 `entityRequestSeq` 模式）。
- 抽屉底部预留「历史版本」区挂载点（本票可留空标题或隐藏，04 接管）。

**后端**：不改（接口 3 已在 01 完成）。

## 决策溯源

- Q8 抽屉单条读取 + 元信息；Q9 Markdown 渲染 + 原文切换
- Q15-1 空态与错误区分；Q15-2 JSON 智能判定
- spec §C 抽屉三点 / 内容判定 / 正文来源

## 约束

- **不**在列表请求里用 `view=full` 拉正文
- 不引入新的 Markdown 库；复用现有 `MarkdownRenderer.vue`
- `MarkdownRenderer` 默认不开 `html: true`（记忆内容是 Agent 写入的外部文本，防注入）；若需开，必须在本票说明理由
- 不改后端

## Acceptance criteria

- [ ] 点击文件行 → 抽屉打开并发起单条读取；元信息六项正确显示
- [ ] Markdown 正文默认渲染；切「原文」显示等宽原始文本；再切回渲染正常
- [ ] 构造 JSON 记忆文件（真实凭证或 mock）→ 默认格式化高亮，可切原文
- [ ] 正文为空 → 「（空文件）」；`contentSizeBytes` 为 null 不报错
- [ ] 长正文抽屉内滚动，元信息可见
- [ ] 快速连点两个文件 → 最终只显示最后一个文件的内容（过期响应不覆盖）
- [ ] 单条读取 404 → 「记忆库或文件不存在，可能已被删除」
