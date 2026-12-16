# RetailLoop 迁移序号约定

## 1. 总原则

1. **代码不做迁移、不做 seed**：`repo.Open()` 只负责连接和 gorm AutoMigrate 的增量 DDL（补缺失的表/列/索引）。基线 schema、数据迁移（改数据、删行、删列）和 seed 数据一律写成 `migrations/` 下的 SQL 脚本。
2. 每个分支自带自己的迁移脚本，命名 `NNN_描述.sql`，按序号递增；PR 自带迁移文件。
3. 禁止在启动代码里新增 `ensureXxx`/`migrateXxx`/`seedXxx` 之类的数据迁移/自愈逻辑（对齐 `AGENTS.md` 与 TDD §2.1/附录 C）。

## 2. 序号分配

- LoopForge 上游既有迁移：`001`–`056`（存在同号多文件，如 `007`、`056`）。
- **RetailLoop 私有迁移：自 `057_` 起顺序追加**，例如 `migrations/057_retailoop_xxx.sql`、`migrations/058_retailoop_yyy.sql`。
- 合并上游新增迁移产生编号冲突时：**追加/重排**并在迁移文件与本文档中写明说明，**不改动既有上游迁移语义**；冲突处置后再全量测试。

## 3. 命名与内容要求

- 文件名：`NNN_描述.sql`，描述用英文下划线（如 `057_add_delivery_connector.sql`）。
- 一个迁移只做一件事；SQL 必须可重复执行判定（幂等优先），并在文件头注释写明目标 schema 版本与回滚/冲突说明（如有）。
- 数据迁移与 DDL 变更分开，避免在同一文件混做破坏性操作。

## 4. 现有迁移基线

`migrations/` 现有 70 个 `*.sql`（编号 `001`–`056`，另含 `seed/` 目录）。这些是 LoopForge 上游迁移，本批不修改。
