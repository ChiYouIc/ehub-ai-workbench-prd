# 05: 回收闭环与记忆库挂载恢复

**What to build:** 本特性在 2026-12-22 收缩中移出代码的三项能力，需在真实凭证验证提交链路后恢复：**回收闭环**（终态判定 → 审计行回填 / 会话归档 / 失败原因落库）、**记忆库挂载**（会话挂载 `memory_library` + `entity_id`）、**单批工单数上限**（随回收恢复重新决策）。三项都依赖提交链路真实跑通，故排在 03 之后、独立成单。

**Blocked by:** 03 提交与投递接口

**Status:** ready-for-agent

## 决策溯源

- PRD v1.5（2026-12-23）「Out of Scope」与「后续版本候选」
- spec 2026-12-23 收缩定稿的「与实现的对齐记录」
- 2026-12-22 代码收缩提交：`0434f741`（改经 AgentAppInvoker）、`3d4ffa38`（移除回收回看与任务 ID 回查）、`23d2161e`（移除单批上限、改读 `BailianPlatformProperties`）

## 收缩时移出了什么（恢复基线）

| 项 | 收缩前（2026-12-21 评审稿） | 当前代码 |
|---|---|---|
| 回收接口 | `POST /work-order/managed-analysis/collect`，入参 `taskId`，返回 `outcome` / `text` | 无；终态只能经 `agent.agentsession` 回看 |
| 终态判定 | 拉全量事件取最后一个 `session_status`，四路映射（`idle+end_turn` / `requires_action` / `terminated` / `running`） | 无 |
| 会话归档 | `SUCCESS` 后归档，失败不归档，归档异常不回滚 | 无 |
| 审计终态 | 提交落 `RUNNING`，回收回填 `SUCCESS` / `ERROR`，同步写 `cost_ms` / token / `finish_reason` | 投递成功即 `SUCCESS` + `finish_reason = accepted` |
| 记忆库挂载 | `resources` 首项 `{type: memory_library, memory_store_id, entity_id}` | `resources` 只有文件 |
| `payload` 契约 | ~~`WorkOrderInvokePayload`~~ | **已废弃**：审计表不引入域内入参列（2026-12-23 收缩定稿） |
| 单批上限 | 工单数 > 7 拒绝；= 0 拒绝 | 只保留 = 0 拒绝（单测 `submitAcceptsAnyBatchSize`） |

## 范围

### 1. 回收闭环

- 恢复 `POST /work-order/managed-analysis/collect`（或按新口径改名），入参 `taskId`（= `ai_agent_invoke_log.id`）
- 终态判定按 spec 原 D7 恢复：取最后一个 `session_status`，四路映射
- `SUCCESS` 回填 `response_json = {"text": ...}`、`cost_ms`、token；`requires_action` / `terminated` / 空输出 → `ERROR` + `error_msg`
- `SUCCESS` 后归档会话；归档异常记 warn 不回滚
- 已是终态的行直接返回，不重复归档 / 覆盖
- **先要决策**：审计行终态语义从「投递成功」改为「托管任务终态」后，提交瞬间的行怎么表达（保留 `RUNNING` 还是新增 `ACCEPTED`）

### 2. 记忆库挂载

- `resources` 首项恢复 `memory_library`
- **先要决策**：`memory_store_id` / `entity_id` 放回请求参数（原 D9）还是应用级参数；`submit` 入参需重新加 `entityId` / `memoryLibraryId`
- 恢复后需同步单测与 `WorkOrderAnalysisServiceTest` 的 `resources` 断言


### 3. 单批工单数上限

- 恢复前先定：平台每会话 8 项资源是否仍是硬约束（挂记忆库则一批最多 7 单）
- 与取数侧解耦：上限应在提交入口校验，而不是靠时间窗「碰巧」不超

## 约束

- 恢复口径以 PRD v1.4 / spec 2026-12-21 评审稿为基线（D4 / D5 / D6 / D7 / D8），与 v1.5 的差异必须先改文档再改代码
- 不重新引入 SDK 直插审计表；审计写入仍走 `AgentAppInvoker` 链路
- 单测须覆盖新增的终态映射，不依赖真实凭证

## Acceptance criteria

- [ ] PRD / spec 已回写为「恢复回收」后的口径（版本升级并注明变更）
- [ ] 回收接口可用：进行中原样返回、`end_turn` 落库并归档、`requires_action` / `terminated` 置 `ERROR` 不归档
- [ ] 重复回收已终态任务不重复归档、不覆盖
- [ ] 审计行终态语义在文档与代码中一致（投递 vs 托管任务）
- [ ] 会话挂载 `memory_library`，`entity_id` 取自请求参数；单测断言 `resources` 首项
- `payload` 契约：已废弃，不落库（2026-12-23 收缩定稿，不在本工单范围）
- [ ] 单批上限口径已决策并在提交入口校验，超限抛参数错误
- [ ] 真实凭证全链路：提交 → 回收 `SUCCESS` + 非空文本 → 控制台会话已归档
