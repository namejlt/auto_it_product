# RetailLoop 工程基线（WB-0）

## 1. Fork 身份

| 项 | 值 |
|---|---|
| 上游仓库 | `https://github.com/Tencent/LoopForge.git` |
| 基线 commit | `d648d89a97225a319d6bc458a2bf252781ef7201`（short `d648d89a`） |
| commit 信息 | `fix(analytics): price CodeBuddy input as cache-inclusive (#1476)` |
| Go module | `agentflow`（`go.mod` 中 `go 1.26.11`） |
| 落库方式 | 取自本地 upstream clone 的 `d648d89a` 已追踪文件整树（4214 个路径）；交接工作区经 `git reset` + `git add -A` 修复 index 空 blob 后逐 blob 核对，与基线一致；导入仅含已追踪文件，不含 `.env`/`.data`/`.idea` 等本地状态文件 |

保持 `module agentflow` 与全部上游文件原样，**不重命名 module、不改内部 import、不重命名入口**，以保持与上游可合并性。

## 2. 上游 remote 与同步

本仓库已新增 `upstream` remote 指向 LoopForge，并记录基线 sha：

```bash
git remote add upstream https://github.com/Tencent/LoopForge.git
git fetch upstream
```

同步流程（后续批次执行，遵循「新增优先于修改」）：

1. `git fetch upstream`
2. `git merge upstream/main`（或对本地分支 `git rebase upstream/main`）
3. 冲突按「新增文件隔离 + 迁移独立段（RetailLoop 自 `057_` 起）+ 全量测试」处理
4. 上游新增迁移编号与 RetailLoop 冲突时，追加/重排并在迁移文件与本文档中写明，不改动既有上游迁移语义

> 详细同步注意事项见上游 [`docs/upstream-sync.md`](../upstream-sync.md)。

## 3. WB-0 新增/改动清单

| 文件/目录 | 类型 | 说明 |
|---|---|---|
| LoopForge `d648d89a` 已追踪文件整树 | 导入 | `cmd/`、`internal/`、`web/`、`chatbot/`、`webtest/`、`e2e/`、`local/`、`scripts/`、`deploy/`、`migrations/`（001–056）、`Makefile`、`go.mod`/`go.sum`、`.github/workflows/`、`LICENSE`、`THIRD_PARTY_NOTICES.md` 等 |
| `README.md` | 改写（RetailLoop 主入口） | 以 RetailLoop 为主文档：项目定位、核心设计原则、当前状态与路线图、架构与模块边界、文档导航、快速开始（构建/配置/启动）、目录结构、开发与迁移约定、测试与持续集成、上游同步、贡献/安全与许可；整合原 `README.RetailLoop.md` 内容并补齐使用入口 |
| `README.LoopForge.md`、`README.LoopForge.zh-CN.md` | 由上游 README 改名保留 | 上游 `README.md` / `README.zh-CN.md` 原文（仅文件头加来源说明并同步交叉链接），供上游同步对照 |
| `docs/RetailLoop/` | 新增 | RetailLoop 文档骨架（本文件 + `development.md` + `migration-convention.md`） |
| `.gitignore` | 追加 | 在 LoopForge `.gitignore` 之上保留并追加 `.agentflow/`（平台 runner 状态） |
| `go.sum` | 与基线一致 | 交接工作区曾相对基线多出 23 行 `.../go.mod` 校验行；实测在基线 `go.sum` 下 `go build ./cmd/agentflow`、`go build ./...`、`go vet ./...`（go1.27.5，`go.mod` 要求 `go 1.26.11`）全部退出码 0 且不回写 `go.sum`，故最终提交的 `go.sum` 与 `d648d89a` 逐字节一致（+0/-0），`go.mod` 亦逐字节一致 |
| 59 个原未跟踪基线文件 | 按基线入库 | `go.sum`(1)、`e2e/coverage/{report.sh,route-coverage.mjs}`(2)、`local/skills/devflow/**`(5)、`scripts/im-sdk-probe/go.sum`(1)、`web/vendor/echarts/**`(5)、`web/vscode-web/node_modules/**`(45) 均为 `d648d89a` 已追踪文件（`.gitignore` 用 `!web/vscode-web/**/node_modules/` 显式放行，非生成物），内容与基线逐文件一致 |

本批**未修改**任何上游 `.go` 源码、`go.mod` 依赖、`migrations/001–056`、`Makefile`、CI 脚本，也未新增任何业务模块代码；上游文件仅 `.gitignore`（追加 `.agentflow/`）与 README 路径整理（拆分主文档/上游原文，见上表）存在差异。
生成物（`bin/`、`web/native-chat/`、`chatbot/node_modules/` 等）不入库；构建/测试前请先执行 `make build-chatbot`（见 `development.md`）。

本批基线提交为 `feat(wb0): fork LoopForge baseline d648d89a and add RetailLoop docs`，随后追加文档整理提交（主 README 以 RetailLoop 为主，并修正评审 F-2/F-3 文档瑕疵）；完整 sha 与验证记录见运行工作区 `implementation.md`、`test-report.md`、`review.md` 与 `git log`。

## 4. 迁移现状

- `migrations/` 保留上游 70 个 `*.sql`（编号 `001`–`056`，存在同号多文件）+ `seed/` 目录，本批未新增、未修改任何 SQL。
- RetailLoop 私有迁移自 `057_` 起顺序追加，详见 [`migration-convention.md`](migration-convention.md)。

## 5. 复用/自研边界

WB-0 只做 fork 落库与文档/CI 基线，不新增执行器协议解析、沙箱调度、Runner 驱动、Git 托管、CI/CD/部署/测试执行引擎、模型推理/训练客户端。治理层业务模块（WB-1+）另拆批派发。
