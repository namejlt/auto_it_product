# RetailLoop

RetailLoop 是基于 [LoopForge](https://github.com/Tencent/LoopForge) 的 AI 研发交付生产线治理层（源码级 fork + 可同步上游）。本仓库在 LoopForge 编排与治理参考底座之上，按需叠加能力授权、产品线/版本、服务目录/分诊、交付连接器、验收包、契约失效、交付形态参数化、隐式解释、薄模型网关等治理层能力；**不重复建设执行器、沙箱、模型适配、CI/CD 或测试执行引擎**。

## 仓库定位与状态

- 上游基线：`github.com/Tencent/LoopForge` @ `d648d89a97225a319d6bc458a2bf252781ef7201`（Go 1.26.11，module `agentflow`）。
- 当前批次：**WB-0 工程基线**——已 fork 落库 LoopForge 源码并建立可构建/可测试基线，未实现任何 RetailLoop 治理层业务模块（WB-1+ 另行拆批派发）。
- 上游 README 与产品说明见 [`README.md`](README.md) / [`README.zh-CN.md`](README.zh-CN.md)；RetailLoop 自身的需求与设计见 [`docs/requirements/`](docs/requirements) 与 [`docs/design/`](docs/design)。

## RetailLoop 开发文档

| 文档 | 内容 |
|---|---|
| [`docs/RetailLoop/baseline.md`](docs/RetailLoop/baseline.md) | fork 身份、上游 remote、同步流程、本批新增/改动清单 |
| [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md) | 构建、测试、数据库与环境变量配置、服务启动、目录结构 |
| [`docs/RetailLoop/migration-convention.md`](docs/RetailLoop/migration-convention.md) | `migrations/NNN_描述.sql` 迁移序号约定（RetailLoop 私有迁移自 `057_` 起） |

## 复用/自研边界（TDD 0.2 / ADR-15）

执行器 CLI 适配、Docker/Native 沙箱、Runner、工作区/检查点、模型适配、Git 集成、引擎状态机、Gate/MCP、知识库、通知、成本/评估直接复用 LoopForge。新增代码必须**新增优先于修改**、模块隔离，扩展既有结构体字段优先用可选 JSON 字段（`omitempty`）+ 迁移，不重命名/删除上游字段，不改写引擎核心语义。

## 快速开始（构建 / 测试）

```bash
# 0) 前置：生成被 Go 嵌入的前端产物 web/native-chat（Node >= 22，npm ci 需网络）
make build-chatbot            # 等价 bash scripts/build-chatbot.sh

# 1) 主模块构建与全量编译
go build -o /tmp/agentflow ./cmd/agentflow
go build ./...

# 2) 测试与静态检查
make test                     # go test -p=16 ./... -count=1 -timeout=4m
go vet ./...
```

`web/embed.go` 通过 `//go:embed` 嵌入 `web/native-chat`，因此**在干净工作区直接 `go build ./cmd/agentflow` 或 `make test` 前必须先执行 `make build-chatbot`**（与上游 CI `platform.yml` 顺序一致）。`web/native-chat/` 与 `bin/` 为生成物，不入库。目录结构、MySQL/环境变量与服务启动方式见 [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md)。
