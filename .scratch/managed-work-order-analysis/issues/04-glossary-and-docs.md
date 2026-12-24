# 04: 术语登记与文档收口

**What to build:** 本特性引入的新概念进入仓库的领域术语表与领域模型文档，后续 PRD、spec、代码注释有统一的词汇可用；工单域的 `package-info` 与父包文档到位。本版本**不要求架构守护测试通过**——SDK 直接嵌入业务代码会触发「dashscope SDK 仅限 llm 包」规则，这个问题留给封装阶段处理。

**Blocked by:** 03 提交与投递接口（内嵌 SDK 调用）

**Status:** ready-for-agent → 已完成（2026-12-23，GLOSSARY/CONTEXT 术语登记 + 工单域/analysis/agent.audit/external 父包 package-info 收口；代码编译通过，工单域单测 28/28 通过）

## 决策溯源

- Q21：`package-info` 与架构文档更新算交付物
- spec D10；文末「术语补充」
- 评审修订（2026-12-21 第三次）：架构守护问题不在本版本处理

## 范围

**GLOSSARY.md** 新增小节「托管工单分析域」，登记四个术语：
- **托管会话（Managed Session）**：百炼托管 Agent 的一次独立运行实例，`sesn_xxx`，创建时快照 Agent 版本并挂载资源；以提交—回收方式驱动。_避免_：sessionId（百炼 Agent 应用的多轮上下文标识）、会话组（本系统的对话主题）
- **托管任务日志（Managed Task Log Entry）**：托管 Agent 一次执行在 `ai_agent_invoke_log` 中的一行，`trace_id` 为工作台生成的调用链路 ID（经会话 `metadata` 透传到平台），`app_code` 标识任务类型。**审计表不引入域内入参列**：会话 ID 在 `response_json.extra.sessionId`，域内入参不落库。
- **工单分析任务（Work-Order Analysis Task）**：托管任务在工单域的实例，`app_code = WORK_ORDER_ANALYSIS`；入参（时间窗 / 工单 ID 列表）由提交入口即时解析，不额外落库。_避免_：托管任务（那是通用概念）、长任务（泛称）
- **记忆实体 ID（entity_id）**：百炼记忆库中按实体隔离的标识，挂载 `memory_library` 时指定。_避免_：账号 ID（本版本手动填写）、memoryId

**CONTEXT.md** 「平台与 Agent 边界」小节补一条：托管会话是 Agent 侧的运行实例标识，不同于 `sessionId`，也不同于本系统的会话组。

**文档收口**：
- 工单域 `package-info.java`：职责 / 结构 / 边界；「已知边界例外」小节登记「SDK 直接调用，待封装后收敛」
- ~~`agent.audit` 的 `package-info` 补一句：`payload` 列由托管任务直接写入~~ **已取消**：审计表不引入该列，`package-info` 同步移除该条写入约束。
- `analysis` 父包 `package-info` 业务域列表加 `workorder`
- `external.tenant` 的 `package-info` 补审批四表
- ~~`docs/sql/ai_agent_invoke_log.sql` 的 `payload` 列已在 02 落地~~ **已取消（2026-12-23 收缩定稿）**：DDL 保持原结构，本工单核对无 `payload` 列。

## 约束

- GLOSSARY 条目格式对齐现有：术语名（中英）、定义、`_避免_` 行
- 术语定义只说「是什么」，不说「做什么」
- 不改守护规则本身；SDK 豁免**不在本工单处理**，只在 `package-info` 登记为例外并写清收敛路径

## Acceptance criteria

- [x] GLOSSARY.md 含「托管工单分析域」小节，四个术语格式与现有条目一致
- [x] CONTEXT.md 「平台与 Agent 边界」含托管会话与 `sessionId` 的区分说明
- [x] 工单域 `package-info.java` 存在，「已知边界例外」登记了 SDK 直接调用及收敛路径
- [x] `analysis` 父包 `package-info` 业务域列表含 `workorder`
- [x] `external.tenant` 的 `package-info` 含审批四表
- [x] DDL 文件可在空库执行（结构核对：无 `payload` 列；未对实库执行 DDL）
- [x] 本 PRD 仓库的 spec `Status` 保持 `ready-for-agent`

## 落地记录（2026-12-23）

- `GLOSSARY.md` 新增「托管工单分析域」小节（四术语）；`CONTEXT.md`「平台与 Agent 边界」补托管会话条目
- `analysis/package-info.java`：业务域计数校正为十四，域列表加 `workorder`，并把 `agent` 依赖说明改为「`workorder` 走托管会话投递、不经 `AnalysisExecutor`」
- ~~`agent/audit/package-info.java`：写入约束补 `payload` 由调用方写入~~ **已取消**：该条已移除。
- `external/package-info.java`：tenant 分包计数校正为 entity×32 / mapper×44 / vo×32，并标注审批四表
- 新增 `external/tenant/package-info.java`：职责 / 审批四表 / 订单系与物流 / 镜像边界
- 验证：`mvn -o compile` 通过；工单域单测 28/28 通过
