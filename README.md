# RetailLoop

RetailLoop 是公司内部的 IT 研发交付生产线：以 [LoopForge](https://github.com/Tencent/LoopForge) 为编排与治理参考底座（**源码级 fork + 可同步上游**），将需求与缺陷按「产品线 → 版本」组织，经多智能体 LOOP 推进澄清、方案设计、开发实现、独立评审与测试验证，并对接外部 Git、CI/CD、部署与测试系统完成集成验证、业务验收与工单回写。

> 本文档对应 RetailLoop PRD v1.6 与 TDD v1.2。当前处于 **WB-0 工程基线** 阶段：LoopForge 基线源码、构建/测试/CI 基线与 RetailLoop 文档骨架已落库；治理层业务模块（WB-1 起）尚未实现。

## 目录

- [项目定位](#项目定位)
- [核心设计原则](#核心设计原则)
- [当前状态与路线图](#当前状态与路线图)
- [架构与模块边界](#架构与模块边界)
- [文档导航](#文档导航)
- [快速开始](#快速开始)
- [目录结构](#目录结构)
- [开发与迁移约定](#开发与迁移约定)
- [测试与持续集成](#测试与持续集成)
- [上游同步](#上游同步)
- [贡献、安全与许可](#贡献安全与许可)

## 项目定位

RetailLoop 面向公司内部的研发交付场景，目标是把「需求 → 可评审代码 → 测试环境可测 → 业务验收 → 交付回写」打通为一条受审计、受门禁约束的流水线：

- **双使用模式**：GDM（引导式交付，面向产品/交付/业务验收，业务语言、零技术配置）与 OGM（编排治理，面向研发与专有维护者）共享同一运行时与审计。
- **AI 编码为执行内核**：复用 Claude Code / Codex / CodeBuddy 等执行器 CLI 与模型能力，RetailLoop 提供企业级编排与治理层（私有上下文知识、零售与合规门禁、可审计交付、业务验收闭环）。
- **外部系统按需对接**：Git 托管（GitHub/GitLab）、跟踪器（TAPD/Jira）、IM 通知、CI/CD、部署、测试与发布系统通过连接器对接；平台不重复建设执行引擎。

## 核心设计原则

1. **编排与治理为核心，执行能力复用**：执行器 CLI 适配、Docker/Native 沙箱、Runner、工作区/检查点、模型适配、Git 集成、引擎状态机、Gate/MCP、知识库、通知、成本与评估直接复用 LoopForge，不自研同类实现。
2. **门禁强制、不可绕过**：生成与评审分离，生成者不得自审或自签；人工门禁、Step-Up 二次认证与移动端审批是运行时一等公民。
3. **外部执行、平台校验证据**：集成合并、部署与测试由外部系统执行；平台负责触发、回调/轮询、证据校验、门禁判定与审计，未接入的环节必须阻断并提示，不得伪装为已完成。
4. **状态持久化与运行快照**：运行状态是持久化状态而非对话；启动时固化 LOOP、角色、规则集、知识与交付形态版本，在途运行不受配置变更影响，可恢复、可追溯。
5. **契约失效与最小重验**：需求、规格、规则、证据或交付形态变化时，受影响的门禁、证据与审批标记为 `stale` 并阻断下游，仅对受影响子图重验（借鉴 opcflow 契约失效语义，不引入第二编排引擎）。
6. **明确不做**：全自动无人值守交付；Agent 自审批；无门禁的“简单模式”；以 GDM 为名的无审计旁路；一期不把“只生成 PR”当作完整交付。

## 当前状态与路线图

**WB-0 工程基线（已完成）**

- 上游基线：`github.com/Tencent/LoopForge` @ `d648d89a97225a319d6bc458a2bf252781ef7201`（Go 1.26.11，module `agentflow`），已以源码级 fork 落库，保持与上游可合并。
- 工程基线：构建、静态检查、测试与 CI 基线可用；迁移与目录约定、开发说明已入档。
- 文档骨架：`docs/RetailLoop/{baseline,development,migration-convention}.md`；PRD/TDD 作为基线输入原样保留。
- **尚未实现**：RetailLoop 治理层业务模块（WB-1 及之后分批派发）。

| 阶段 | 主要内容 | 状态 |
|---|---|---|
| WB-0 工程基线 | LoopForge 源码落库、构建/测试/CI 基线、RetailLoop 文档骨架 | 已完成 |
| P1（MVP，约 10–14 周） | 治理与权限基线、Step-Up 与移动审批、产品线/版本、服务目录与分诊、外部交付连接器与验收包、规则包、契约失效、交付形态参数化、隐式治理解释器、薄模型网关、私有上下文知识层基础 | 待派发 |
| P2（约 4–6 周） | 多仓并行与子 SOP、接管与检查点完善、预发/生产发布触发、Jira 深度映射、通知与运营台完善、知识库连接器 | 规划 |
| P3 / P4 | 合规与零售规则全量、度量看板与 Run Eval；受控自进化（默认关闭）与开源发布准备（按需） | 规划 |

路线图依据见 [`docs/design/RetailLoop-TDD-v1.2.md`](docs/design/RetailLoop-TDD-v1.2.md) §14 与 [`docs/requirements/RetailLoop-PRD-v1.6.md`](docs/requirements/RetailLoop-PRD-v1.6.md) §9。

## 架构与模块边界

**逻辑分层**

| 层 | 职责与落点 |
|---|---|
| 交互层 | GDM/OGM 工作台、产品线与版本交付视图、验收包与移动端审批、运营台、LOOP 设计器（`web/`、`chatbot/`） |
| 接入层 | REST/JSON API、SSE/轮询订阅、MCP 入口、静态资源嵌入（`cmd/agentflow`、`internal/httpapi`） |
| 编排执行层 | LOOP 图调度、节点执行、条件路由与汇合、打回/重试、门禁强制、审批等待、预算与检查点恢复（`internal/engine`） |
| 能力与适配层 | 执行器 CLI 适配、沙箱驱动、Runner、工作区、MCP 客户端/服务端、知识库、Git 与交付连接器（`internal/runtime`、`internal/runner`、`internal/knowledge`、`internal/mcpclient`、`internal/mcpserver` 等） |
| 数据层 | MySQL + gorm 持久化；显式 SQL 迁移（`internal/repo`、`migrations/`） |

**WB-1 起新增的治理层模块（规划）**

`internal/capability`（能力授权）、`internal/stepup`（二次认证）、`internal/productline`（产品线/版本）、`internal/intake`（服务目录/分诊）、`internal/delivery`（外部交付连接器）、`internal/acceptance`（验收包）、`internal/governance`（治理资产受控变更）、`internal/rulepack`（零售/合规规则包）、`internal/gateexplain`（隐式治理解释器）、`internal/profile`（交付形态参数化）、`internal/contract`（契约失效与传播）、`internal/modelgw`（薄模型治理网关）、`internal/ops`（产线运营台）等；具体分批见 TDD §14。

**边界约束**

- 能用 LoopForge 现有执行器、沙箱、Runner、模型适配与 Git 集成完成的，禁止新增同类实现。
- 不引入第二编排引擎、第二状态机或第二事实源；扩展优先通过适配器、连接器与可选字段（`omitempty`）完成。
- 治理层新增代码集中在上述模块与 `web/`、`chatbot/` 的业务侧交互，保持与上游的可合并性。

## 文档导航

| 文档 | 内容 |
|---|---|
| [`docs/requirements/RetailLoop-PRD-v1.6.md`](docs/requirements/RetailLoop-PRD-v1.6.md) | RetailLoop 产品需求（PRD v1.6）：定位、范围、功能需求与验收标准 |
| [`docs/design/RetailLoop-TDD-v1.2.md`](docs/design/RetailLoop-TDD-v1.2.md) | RetailLoop 技术设计（TDD v1.2）：架构、数据模型、引擎集成、门禁、交付与实施计划 |
| [`docs/RetailLoop/baseline.md`](docs/RetailLoop/baseline.md) | 上游 fork 身份、`upstream` remote、同步流程与 WB-0 改动清单 |
| [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md) | 目录结构、构建、测试、MySQL/环境变量与服务启动说明 |
| [`docs/RetailLoop/migration-convention.md`](docs/RetailLoop/migration-convention.md) | `migrations/NNN_描述.sql` 迁移命名与序号约定（RetailLoop 私有迁移自 `057_` 起） |
| [`README.LoopForge.zh-CN.md`](README.LoopForge.zh-CN.md) / [`README.LoopForge.md`](README.LoopForge.md) | 上游 LoopForge 基线 README 原文（简体中文 / English），供上游同步对照 |
| [`docs/deployment.md`](docs/deployment.md) / [`docs/upstream-sync.md`](docs/upstream-sync.md) | 部署说明 / 上游同步说明 |
| [`AGENTS.md`](AGENTS.md) / [`CONTRIBUTING.md`](CONTRIBUTING.md) / [`SECURITY.md`](SECURITY.md) | 仓库开发约定 / 贡献指南 / 安全披露 |

## 快速开始

**环境要求**：Go ≥ 1.26.11（与 `go.mod` 一致）、Node ≥ 22 与 npm、GNU Make、MySQL 8.x；MySQL 集成测试需要 Docker。

### 1. 构建与本地验证

```bash
# 生成被 web/embed.go 嵌入的前端产物 web/native-chat（需联网安装 npm 依赖；生成物不入库）
make build-chatbot

# 主模块构建、全量 Go 编译与静态检查
go build -o /tmp/agentflow ./cmd/agentflow
go build ./...
go vet ./...

# 单元/包测试（全量测试建议在 Linux/CI 环境执行）
make test

# MySQL 集成测试（一次性本地容器，跑完自动清理，不触碰外部数据库）
make test-mysql
```

> 干净检出必须先执行 `make build-chatbot`，否则 `go build` / `go test` 会因嵌入目录 `web/native-chat/` 缺失而失败（与上游 CI 顺序一致）。

### 2. 配置与启动

```bash
# 首次安装/启动：生成 .env（数据库与会话密钥）并按 compose.yaml 固定镜像后台启动
./start.sh

# 常用运维命令
./start.sh logs          # 查看平台日志
./start.sh stop          # 停止容器，保留数据卷
./start.sh restart       # 重启平台
./start.sh dev           # 用本仓库源码构建并启动（compose.dev.yaml）

# 仅源码前台运行（需要可用的 MySQL 与已生成的 .env）
make run
```

- 默认访问地址：`http://localhost:8090`（由 `.env` 中的 `AGENTFLOW_HTTP_PORT` 控制）。
- 数据库迁移与 seed 通过 `migrations/NNN_描述.sql` 与部署流程显式执行，不在应用启动代码中做数据迁移。
- 完整环境变量（`.env.example`）、MySQL 配置与启动方式见 [`docs/RetailLoop/development.md`](docs/RetailLoop/development.md) 与 [`docs/deployment.md`](docs/deployment.md)。

## 目录结构

```text
.
├── cmd/               # 入口：agentflow、agentflow-mcp、agentflow-runner、agentflow-gate-mcp、loopforge-account
├── internal/          # Go 领域实现（engine、repo、httpapi、runtime、runner、knowledge、mcpclient、mcpserver 等）
├── web/               # Web 前端与嵌入静态资源（生成物 web/native-chat/ 不入库）
├── chatbot/           # Chatbot 前端（独立 npm 包，node_modules 不入库）
├── webtest/           # Web 测试
├── e2e/               # 端到端测试与覆盖率工具
├── local/             # 本地/社区工作流运行时（遵循 local/AGENTS.md）
├── scripts/           # 安装、配置、构建、测试、镜像与扫描脚本
├── deploy/            # 部署资产
├── migrations/        # 显式 SQL 迁移（NNN_*.sql + seed/）；上游 001–056，RetailLoop 自 057_ 起
├── docs/              # RetailLoop 需求/设计/基线文档、API、部署与上游说明
│   ├── requirements/RetailLoop-PRD-v1.6.md
│   ├── design/RetailLoop-TDD-v1.2.md
│   └── RetailLoop/{baseline,development,migration-convention}.md
├── Makefile / Dockerfile / compose.yaml / start.sh / .env.example
└── go.mod / go.sum    # module agentflow（go 1.26.11，与上游一致）
```

## 开发与迁移约定

- 修改前先阅读 [`AGENTS.md`](AGENTS.md)：`internal/repo` 按领域划分 Repo，`internal/httpapi` 按领域划分 handler，不跨领域挂方法；前端设计约束见其对应章节。
- **代码不做迁移、不做 seed**：`repo.Open()` 仅负责连接与 gorm AutoMigrate 的增量 DDL；schema 变更、数据迁移与 seed 一律写入 `migrations/NNN_描述.sql`，禁止在启动路径新增 `ensureXxx`/`migrateXxx`/`seedXxx` 类自愈逻辑。
- 迁移文件由分支自带，命名 `NNN_描述.sql`，按序号递增；RetailLoop 私有迁移自 `057_` 起顺序追加，不改写上游 `001–056` 的语义（详见 [`docs/RetailLoop/migration-convention.md`](docs/RetailLoop/migration-convention.md)）。
- 保持 `module agentflow`、入口名与上游目录结构不变，遵循「新增优先于修改、模块隔离、可选字段扩展 + 迁移、不改引擎核心语义」。
- 不提交 `.env`、密钥、个人数据或内部部署私有文件；生成物（`bin/`、`web/native-chat/`、`node_modules/` 等）已被 `.gitignore` 忽略，不入库。

## 测试与持续集成

- CI 工作流位于 `.github/workflows/`：`validate.yml`（静态校验）、`platform.yml`（Go/前端构建与测试）、`e2e.yml`、`image.yml`、`release.yml`、`release-local.yml`（后四项为上游发布/镜像基线，随后续发布流程使用）。
- 提交前建议至少执行：`make build-chatbot && go build ./... && go vet ./... && make test`；涉及持久化层变更时追加 `make test-mysql`。
- 全量 `make test` 依赖 PTY、Unix domain socket、Chromium 与嵌套沙箱等宿主能力；受限容器/沙箱环境中可能出现环境性失败，应在 GitHub Actions 或完整 Linux 环境复跑确认，不以子集通过冒充全量通过。
- WB-0 基线验证记录（源码构建、全量编译、`go vet`、定向测试与部署冒烟）见运行交付记录；完整 AI 编排与外部交付闭环在后续批次验收。

## 上游同步

`upstream` remote 指向 `https://github.com/Tencent/LoopForge.git`，基线提交为 `d648d89a97225a319d6bc458a2bf252781ef7201`。同步流程：

```bash
git fetch upstream
git merge upstream/main            # 或对本地分支 rebase upstream/main
```

合并时遵循「新增文件隔离 + 迁移独立段（RetailLoop 自 `057_` 起）+ 全量测试」处理冲突；若上游新增迁移编号与 RetailLoop 冲突，追加/重排并写明说明，不改动既有上游迁移语义。详见 [`docs/RetailLoop/baseline.md`](docs/RetailLoop/baseline.md) 与 [`docs/upstream-sync.md`](docs/upstream-sync.md)。

## 贡献、安全与许可

- 贡献流程与提交规范见 [`CONTRIBUTING.md`](CONTRIBUTING.md)；仓库内的 AI/人类贡献者均须遵守 [`AGENTS.md`](AGENTS.md)。
- 安全问题请按 [`SECURITY.md`](SECURITY.md) 披露，不要公开提交漏洞细节、凭据或内部数据。
- 本项目基于 LoopForge（MIT）fork，保留 [`LICENSE`](LICENSE) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。
