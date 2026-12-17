# 05: 卡点记录覆盖式 upsert 与行级抢占

**What to build:** 让「每客户一条卡点记录」这个不变量在并发与重复触发下都成立：同一客户无论被定时任务、手动重算还是重复投递触发多少次，表里只留最新一态；并发触发同一客户时不会重复计算/重复落库。

- **覆盖式 upsert**：按 `customer_id` 唯一键 upsert；重复分析成功 → 覆盖旧行，不产生第二条记录；`run_failed` 清零、`fail_count` 归零。
- **失败面语义**：失败仅回写 `run_failed=1` + `run_error` + `fail_count` 累加；结论列（`risk_level`/`summary`）保留上一次成功态，清空即视为本次未产出结论。失败路径不产生第二条记录。
- **行级抢占**：计算前用单条原子 `UPDATE ... SET run_state='RUNNING' WHERE run_state='IDLE'`；**影响行数 0 则跳过**（该客户已在计算中），后到触发幂等跳过。
- **并发幂等**：同一客户重复分析以 upsert 覆盖，不重复计算、不产生重复记录（消费侧幂等由本表保证）。
- **审计回填**：`crt_time`/`upd_time`/`upd_user`/`upd_name` 沿用画像域命名与快照回填模式（异步落库 UserContext 快照）。

**契约引用:** [contract.md §1（DDL 主键列）§4（`runState` 枚举）§6（DDL 唯一来源）](../contract.md)。入参形态（`risk_level` + `summary`）来自 04；本工单**不新增列**，仅维护契约列的写入语义。

**Blocked by:** 01（独立子模块、卡点表与枚举/常量）。

**Status:** ready-for-agent

- [ ] 同一客户连续两次成功分析：表里仍只有一行，且为最新结论，`run_failed` 清零
- [ ] upsert 的列集与 contract §1 DDL 完全一致（不新增/不用别名列）
- [ ] 已存在记录时再次分析：走 upsert 更新而非新增行；唯一键冲突受控
- [ ] 失败写入：仅失败面变化，结论列不被清空/覆盖
- [ ] 抢占语义：`run_state` 非 IDLE 时原子 UPDATE 影响行数 0，本次触发跳过且不计算
- [ ] 并发/重复触发（同客户多线程或多条消息）下不会产生第二行，也不会重复计算
- [ ] 审计字段（含 `upd_user`/`upd_name` 快照）在同步与异步两条路径都正确回填
