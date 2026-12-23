# 05: 术语登记与文档收口

**What to build:** 仓库根 `GLOSSARY.md` 新增「记忆库（Memory Store）」「记忆文件（Memory）」「记忆版本（Memory Version）」三个词条，并在「百炼平台侧」分节的 `memoryId` 词条旁明确三者与「百炼记忆库（`memory_library`）」「长期记忆」是不同资源，避免后续 PRD / spec 混用。同时在 `docs/agents/work-items.md`「活跃特性」表把本特性的工单状态更新为 01–04 已完成。

**Blocked by:** 04 历史版本——列表与单版本正文

**Status:** ready-for-agent

## 范围

- `GLOSSARY.md`「百炼平台侧」分节新增三词条，定义与「避免」列照 spec Further Notes「术语登记」表：
  - **记忆库（Memory Store）**：百炼托管 Agent 的持久化挂载资源，内部为带路径的文件树，ID 格式 `memstore_xxx`；与「百炼记忆库（`memory_library`）」「长期记忆」是三套不同资源。避免：记忆空间（spec 旧词，指向 `memoryId`）、记忆管理页（那是长期记忆）
  - **记忆文件（Memory）**：记忆库内的一个文件，ID 格式 `mem_xxx`，有路径与当前版本。避免：记忆条目（那是 9954 的抽取单元）
  - **记忆版本（Memory Version）**：记忆文件的一次快照，ID 格式 `memver_xxx`，由 created / modified / deleted 操作产生，可被擦除。避免：历史记录
- 现有 `memoryId（记忆体标识）` 词条的「避免」列补一句「与 Memory Store 的记忆文件 ID（`mem_xxx`）不是同一概念」。
- `CONTEXT.md` **不改**（Memory Store 查看是工具能力，不引入新领域概念；若实现期发现需要，回本票补）。
- `docs/agents/work-items.md` 活跃特性表：工单列改「01–05 已完成」，状态列改「spec 待收敛（实现合入后改 `done`）」。

## 决策溯源

- spec Further Notes「术语登记（待入 GLOSSARY）」表
- 硬规则 3：用语以 `GLOSSARY.md` 为准，文档间术语保持一致

## 约束

- 只增不删：不改动现有词条定义（除 `memoryId` 词条「避免」列追加一句）
- 词条格式与现有「百炼平台侧」分节一致（加粗术语 + 冒号 + 定义 + `_避免_`）
- 不新建 ADR（本特性无跨特性架构决策）

## Acceptance criteria

- [ ] `GLOSSARY.md` 出现三个新词条，格式与同节一致
- [ ] `memoryId` 词条「避免」列含与 `mem_xxx` 的区分说明
- [ ] 全仓库 grep「记忆空间」仅出现在 `.scratch/memory-management/spec.md`（旧词，不属本票改）与归档目录
- [ ] `work-items.md` 活跃特性表状态已更新
