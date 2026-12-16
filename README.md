# RetailLoop

RetailLoop 是公司内部 IT 研发交付生产线：以 [LoopForge](https://github.com/Tencent/LoopForge) 为编排与治理参考底座（**源码级 fork + 可同步上游**），在其上叠加治理层能力（能力授权、产品线/版本、服务目录/分诊、交付连接器、验收包、契约失效、交付形态参数化、隐式解释、薄模型网关等），对接外部 Git / CI/CD / 部署 / 测试系统。

> **复用/自研边界（TDD §0.2 / ADR-15）**：执行器 CLI 适配、Docker/Native 沙箱、Runner、工作区/检查点、模型适配、Git 集成、引擎状态机、Gate/MCP、知识库、通知、成本/评估**直接复用 LoopForge**，不重复建设执行器、沙箱、模型适配、CI/CD 或测试执行引擎。

## 当前状态（WB-0 工程基线）

- 上游基线：`github.com/Tencent/LoopForge` @ `d648d89a97225a319d6bc458a2bf252781ef7201`（Go 1.26.11，module `agentflow`），已以源码级 fork 落库并保持可构建、可测试。
- 本批范围：仅工程基线（LoopForge 源码落库、构建/测试命令、CI 配置、RetailLoop 文档骨架）。
- **尚未实现** RetailLoop 治理层业务模块（WB-1 及之后另行拆批派发）。
- 需求与设计基线：[`docs/requirements/RetailLoop-PRD-v1.6.md`](docs/requirements/RetailLoop-PRD-v1.6.md)、[`docs/design/RetailLoop-TDD-v1.2.md`](docs/design/RetailLoop-TDD-v1.2.md)（作为基线输入，不在 WB-0 改写）。

## 文档导航

| 文档 | 内容 |
|---|---|
| [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md) | 目录结构、构建、测试、MySQL/环境变量配置、服务启动 |
| [`docs/RetailLoop/migration-convention.md`](docs/RetailLoop/migration-convention.md) | `migrations/NNN_描述.sql` 迁移序号约定（RetailLoop 私有迁移自 `057_` 起） |
| [`docs/RetailLoop/baseline.md`](docs/RetailLoop/baseline.md) | fork 基线身份、上游 remote 与同步流程、WB-0 新增/改动清单 |
| [`docs/requirements/RetailLoop-PRD-v1.6.md`](docs/requirements/RetailLoop-PRD-v1.6.md) | RetailLoop 产品需求（PRD） |
| [`docs/design/RetailLoop-TDD-v1.2.md`](docs/design/RetailLoop-TDD-v1.2.md) | RetailLoop 技术设计（TDD） |
| [`README.LoopForge.zh-CN.md`](README.LoopForge.zh-CN.md) / [`README.LoopForge.md`](README.LoopForge.md) | 上游 LoopForge 基线 README 原文（简体中文 / English，保留用于上游同步对照） |
| [`docs/deployment.md`](docs/deployment.md) / [`docs/upstream-sync.md`](docs/upstream-sync.md) | 上游部署说明 / 上游同步说明 |

## 快速开始

前置：Go ≥ 1.26.11、Node ≥ 22 与 npm、GNU Make；数据库为 MySQL 8.x。

```bash
# 0) 前置：生成被 web/embed.go 嵌入的前端产物 web/native-chat（需网络拉 npm 依赖）
make build-chatbot            # 等价 bash scripts/build-chatbot.sh

# 1) 主模块构建与全量 Go 编译
go build -o /tmp/agentflow ./cmd/agentflow
go build ./...

# 2) 测试与静态检查
make test                     # go test -p=16 ./... -count=1 -timeout=4m
go vet ./...

# 3) MySQL 集成测试（需要 Docker，一次性本地容器，不改动外部库）
make test-mysql
```

> 干净工作区必须先执行 `make build-chatbot`（生成物 `web/native-chat/` 被 `.gitignore` 忽略，不入库），否则 `go build` / `go test` 会因嵌入目录缺失失败（与上游 CI `.github/workflows/platform.yml` 顺序一致）。完整说明、环境变量与 MySQL 配置、`make run` / `./start.sh` / `docker compose` 启动方式见 [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md)。

## 目录与迁移约定（摘要）

- 目录：`cmd/`（入口：`agentflow`、`agentflow-mcp`、`agentflow-runner`、`agentflow-gate-mcp`、`loopforge-account`）、`internal/`（Go 领域实现）、`web/` `chatbot/` `webtest/` `e2e/`（前端与测试）、`local/` `scripts/` `deploy/`、`migrations/`、`docs/`。
- 迁移：`repo.Open()` 只做连接与 gorm AutoMigrate 的增量 DDL；**数据迁移与 seed 一律写 `migrations/NNN_描述.sql`**，禁止在启动代码里做数据迁移/seed。
- 序号：上游既有迁移为 `001`–`056`；**RetailLoop 私有迁移自 `057_` 起顺序追加**，不改动既有上游迁移语义；与上游新增编号冲突时追加/重排并写明说明。详见 [`docs/RetailLoop/migration-convention.md`](docs/RetailLoop/migration-convention.md)。

## 上游基线与同步

保持 `module agentflow`、入口名与上游文件结构原样，遵循「新增优先于修改、模块隔离、扩展字段用可选 JSON 字段（`omitempty`）+ 迁移、不改写引擎核心语义」，以保留与 LoopForge 的上游可合并性。`upstream` remote 指向 `https://github.com/Tencent/LoopForge.git`，同步流程见 [`docs/RetailLoop/baseline.md`](docs/RetailLoop/baseline.md) 与 [`docs/upstream-sync.md`](docs/upstream-sync.md)。

## 许可

本项目基于 LoopForge（MIT）fork，保留 [`LICENSE`](LICENSE) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
