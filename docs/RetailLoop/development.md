# RetailLoop 开发说明（WB-0 基线）

## 1. 目录结构（关键项）

```
auto_it_product/
├── cmd/                 # 入口：agentflow、agentflow-mcp、agentflow-runner、agentflow-gate-mcp、loopforge-account
├── internal/            # Go 领域实现（repo / httpapi / engine 等）
├── web/ chatbot/ webtest/ e2e/   # 前端与端到端测试
├── local/               # 安装包与本地化脚本（local/AGENTS.md 见其内部约定）
├── scripts/             # 构建/安装/检查脚本
├── deploy/              # 部署资源
├── migrations/          # 手动 SQL 迁移：NNN_描述.sql（详见 migration-convention.md）
├── docs/
│   ├── requirements/    # RetailLoop PRD（既有，保留）
│   ├── design/          # RetailLoop TDD（既有，保留）
│   └── RetailLoop/      # RetailLoop 文档骨架（新增）
├── go.mod / go.sum      # module agentflow；go 1.26.11（最低版本）
├── Makefile             # build / test / test-mysql / run 等目标
├── compose.yaml         # mysql + platform（发布镜像）
├── compose.dev.yaml     # 本地源码构建叠加
├── README.md            # RetailLoop 主文档入口（本仓库主 README）
└── README.LoopForge.md / README.LoopForge.zh-CN.md  # 上游 LoopForge 基线 README 原文（EN / ZH，保留用于上游同步对照）
```

## 2. 构建

前置：Go ≥ 1.26.11（本仓库 CI 用 `setup-go` + `go-version-file: go.mod`）；Node ≥ 22 与 npm（用于构建被嵌入的前端产物，`npm ci` 需可访问 npm registry）；GNU Make。

> **关键前置**：`web/embed.go` 用 `//go:embed` 无条件嵌入 `web/native-chat`，该目录由 `bash scripts/build-chatbot.sh`（`make build-chatbot`）生成且被 `.gitignore` 忽略。**干净工作区必须先执行 `make build-chatbot`，否则 `go build ./cmd/agentflow`、`go build ./...`、`make test`、`go vet ./...` 都会因 `pattern all:native-chat: no matching files found` 失败**（与上游 CI `.github/workflows/platform.yml` 的 `setup-node 22` → `bash scripts/build-chatbot.sh` → `go test ./...` 顺序一致）。

> 环境注意（Node 版本）：`build-chatbot.sh` 会并行执行 `chatbot` 的 vitest 测试与 vite 构建。在 Node ≥ 25/26 上，Node 内置的实验性 WebStorage 全局会遮蔽 jsdom 的 `localStorage`，导致部分前端测试报 `Cannot read properties of undefined (reading 'clear')`；使用 `NODE_OPTIONS=--no-experimental-webstorage make build-chatbot` 可恢复全部测试通过（上游 CI 使用 Node 22，无此问题）。

```bash
# 0) 前置：构建并被嵌入前端产物 web/native-chat（Node ≥ 22，需网络拉 npm 依赖）
make build-chatbot

# 主模块构建（WB-0 验收首选）
go build -o /tmp/agentflow ./cmd/agentflow

# 全量 Go 包构建
go build ./...

# 构建全部二进制（agentflow / agentflow-mcp / agentflow-runner / agentflow-gate-mcp）
# 目标依赖 build-chatbot，产物输出到 bin/
make build
```

`make build` 会自动先执行 `bash scripts/build-chatbot.sh`，并在 `bin/` 下产出各二进制；`bin/`、`web/native-chat/`、`chatbot/node_modules/` 均为生成物，不入库。

> 环境注意（非产品依赖）：若运行环境注入了不完整的 `GIT_CONFIG_*` 变量（如只有 `GIT_CONFIG_COUNT`/`GIT_CONFIG_VALUE_*` 缺 `GIT_CONFIG_KEY_*`），`git` 命令与 `go build` 的 VCS stamping 均会报 `exit status 128`；执行前先 `unset GIT_CONFIG_COUNT GIT_CONFIG_KEY_0 GIT_CONFIG_KEY_1 GIT_CONFIG_VALUE_0 GIT_CONFIG_VALUE_1 GIT_CONFIG_PARAMETERS` 即可。不要用 `-buildvcs=false` 冒充正常构建结果，仅可作为隔离诊断手段。

## 3. 测试

```bash
# 前置：先完成第 2 节的 `make build-chatbot`

# 单元/包测试（WB-0 验收首选）
make test
# 等价于：
GOCACHE=$(GOCACHE) go test -p=16 ./... -count=1 -timeout=4m

# 静态检查（对齐 CI platform.yml）
go vet ./...

# MySQL 集成测试（需要 Docker，一次性本地容器，DSN 仅绑定 127.0.0.1，跑完即删）
make test-mysql
```

- `make test` 与 `go vet ./...` 同样依赖已生成的 `web/native-chat` 嵌入产物。
- `make test-mysql` 只跑 `./internal/repo/`，DSN 为 `root:root@tcp(127.0.0.1:33306)/agentflow_it`，不触碰外部数据库。
- 前端/真实浏览器相关测试不在 WB-0 Go 基线验收范围内；CI `platform.yml` 已 skip 真实浏览器测试。

## 4. 数据库与环境变量

数据库：MySQL 8.x + gorm。`repo.Open()` 只做连接与 gorm AutoMigrate 的增量 DDL（补缺表/列/索引），**不做数据迁移、不做 seed**；数据/schema 变更一律写 `migrations/NNN_描述.sql`（见 `migration-convention.md`）。

关键环境变量（模板见 `.env.example`，`./start.sh` 或 `bash scripts/configure.sh` 会生成 `.env`）：

| 变量 | 用途 | 示例 |
|---|---|---|
| `AGENTFLOW_HTTP_PORT` | 平台 HTTP 端口（宿主机侧） | `8090` |
| `AGENTFLOW_MYSQL_DSN` | 平台主库 DSN | `loopforge:REPLACE_ME@tcp(127.0.0.1:33315)/loopforge` |
| `AGENTFLOW_SESSION_SECRET` | 会话签名密钥（64 位随机 hex） | `REPLACE_WITH_64_RANDOM_HEX_CHARACTERS` |
| `AGENTFLOW_AUTH_REQUIRED` | 是否强制登录 | `true` |
| `LOOPFORGE_DB_PASSWORD` / `LOOPFORGE_DB_ROOT_PASSWORD` | Compose MySQL 密码 | `REPLACE_ME` |
| `LOOPFORGE_MYSQL_PORT` | Compose MySQL 宿主机端口 | `33315` |
| `AGENTFLOW_PLATFORM_MCP_URL` | 平台对外 MCP 地址（可选） | （空） |
| `AGENTFLOW_GONGFENG_HOST` / `AGENTFLOW_TAPD_HOST` | 托管 Git / TAPD 主机（可选） | （空） |

其余可选变量（模型、审批网段、进化、预览等）见 `.env.example` 与 `docs/deployment.md`。

## 5. 启动服务

```bash
# 源码直接启动（开发，依赖本地 MySQL 与 .env）
make run              # 等价于 GOCACHE=$(GOCACHE) go run ./cmd/agentflow

# 发布镜像安装/启动（Docker Compose，推荐）
./start.sh            # 首次运行生成 .env 并后台启动
./start.sh logs       # 跟随平台日志
./start.sh stop       # 停止容器，保留数据
./start.sh dev        # 以本仓库源码构建并启动（compose.dev.yaml）

# 仅启动本地 MySQL 容器（供源码开发用）
docker compose --profile platform up mysql
```

启动前需先运行 `./start.sh`（或 `bash scripts/configure.sh`）生成 `.env` 并配置 MySQL 凭据；完整部署说明见 `docs/deployment.md`。
