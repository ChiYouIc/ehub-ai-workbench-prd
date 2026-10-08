# 03: ehub 售后命中标记（同步 job + 监控表 JSON 列）

**What to build:** ehub 监控同步 job 执行时，对每条监控数据计算命中的售后配置（`after_sales_auto_task_setting`，按现动作枚举 4 项语义），以 JSON 快照落监控表新增列（命中配置 ID + 动作 + 命中条件快照）。规则改动下一轮同步生效。

**Blocked by:** 00（人工执行监控表加列 DDL——见 issues/00-db-ddl-manual.md）。

**Status:** ready-for-agent

- [ ] 监控表新增 JSON 列，同步 job 落命中快照，未命中为空值（S3 接缝）
- [ ] 单测（方法级，mock 售后配置与监控数据）：构造配置组合（自动退款开/关、自动售后开/关、物流商赔付开/关）断言 JSON 快照与配置一致
- [ ] 配置改动后下一轮同步 job 产出新快照
- [ ] 监控同步链路既有行为不因加列与命中计算而劣化（同步时长、既有字段写入）
