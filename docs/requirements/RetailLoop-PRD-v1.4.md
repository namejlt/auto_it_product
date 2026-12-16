# RetailLoop 产品需求说明书（细化版 v1.4）

| 项 | 内容 |
|---|---|
| 产品名称 | RetailLoop（公司内部 IT 服务生产线） |
| 文档版本 | v1.4（基于 LoopForge 代码基线细化，可替换 v1.3） |
| 主要参考 | LoopForge 源码 `/Users/tynam/work/code/github.com/tencent/loopforge`，commit `d648d89a`（2026-12，Go 1.26.11 模块 `agentflow`） |
| 适用对象 | 产品、研发、架构、测试、安全合规、流程维护者、业务需求方 |
| 文档状态 | 需求基线，供技术设计（见 `docs/design/RetailLoop-TDD-v1.0.md`）与实现验收使用 |

> 阅读说明：本版在 v1.3（双使用模式、无 SaaS/私有化区分、一期聚焦 AI 编排）基础上，逐项对齐 LoopForge 的领域模型、执行语义与工程边界。文中“LoopForge 依据”给出可直接查证的代码/文档位置；“需求编号”采用域前缀（MODE/REQ/ROLE/SOP/GATE/HUM/WS/EXE/TOOL/KB/DEL/SYNC/GOV/MET/EVO/CFG/NFR），与 v1.3 FR 编号的对照见附录 A。

## 变更记录

| 版本 | 变更摘要 |
|---|---|
| v1.0 | 初版：多智能体编排、角色/SOP/门禁、零售特化、SaaS/私有化参数化 |
| v1.1 | 引入双使用模式（引导式交付 / 编排治理）；明确权限收窄、界面简化、治理审计后台强制；新增交付接口与审计 |
| v1.2 | 明确术语边界；补领域模型、运行治理策略、接管与再验证、并行汇合、安全与提示注入、进度与验收口径 |
| v1.3 | 落地首批决策：内部 IT 服务生产线、单租户、内网/外网自托管、开源可部署、取消 SaaS/私有化双形态；一期聚焦 AI 编排需求到交付全环节；TAPD/Jira；等保 2.0 最新与最新数据分类分级；模型自选；成本参照 LoopForge；人工签字二次认证 + 移动端审批 |
| v1.4 | 基于 LoopForge 源码细化：节点/边/条件路由/汇合规则/打回与重试/产物契约/门禁结果/工作区/沙箱/执行机器/知识库/MCP/通知/自进化等全部落到具体机制与字段；需求条目域化编号；新增 CFG、WS、EXE、TOOL、KB、SYNC、GOV、MET、EVO 细化条目；更新验收标准与路线图；附录给出 LoopForge 代码依据与 v1.3 对照 |

---

## 1. 产品定位与范围

### 1.1 定位

RetailLoop 是公司内部的 **IT 服务生产线**：把业务/产品提出的需求或缺陷，经 AI 多智能体 LOOP（由 Agent 节点、Script 节点、人工审批节点与子 SOP 组成）从需求分析推进到可评审交付物（PR/MR、工单回写、验收结论、交付摘要）。

系统部署在公司内网或外网均可，内部为**单租户**；如开源发布，任何组织可自行部署。平台自身不存在 SaaS 与私有化两套交付形态。

**基本范式**：人设定标准 → Agent 执行标准 → 运行时与门禁强制标准 → 人做关键判断。

### 1.2 一期范围（AI 编排主链）

一期以打通 **需求到交付全环节** 为核心，覆盖：

1. **需求/缺陷接入**：平台手工创建，或从 TAPD/Jira 导入；保留来源与外部引用。
2. **澄清与分析**：结构化澄清问答（问题/选项/自由文本/附件），生成可执行规格与验收标准。
3. **LOOP 编排与运行**：项目/仓库绑定 → 按 Playbook 绑定 LOOP → 预检 → 运行（Agent/Script/Approval/子 SOP，串行/并行/条件路由/打回）。
4. **门禁**：脚本检查、独立评审 Agent、人工审批、MR 门禁；结果结构化、不可绕过。
5. **工作区与执行**：隔离运行工作区、Docker/Native 沙箱、执行机器 Runner；可接管、编辑、检查点恢复。
6. **交付**：生成 PR/MR（不自动合并）、回写 TAPD/Jira、生成业务语言摘要与验收结论。
7. **治理与可观测**：预算/重试/熔断、事件与遥测、租约与恢复、成本计量、审计追溯。
8. **双使用模式**：引导式交付模式（GDM）与编排治理模式（OGM）共享同一运行时与审计。

### 1.3 二期及以后（按需）

- 多仓并行、子 SOP 复用、Playbook 组合、接管与再验证完整版、知识库连接器、运行评估（Run Eval）、复盘与 SOP 模板库。
- 合规与零售规则集（等保 2.0 最新、最新数据分类分级、零售业务分支覆盖）。
- 受控自进化（RSI）：提案、回放、灰度、回滚（默认关闭，人工确认）。
- 会话工作区、定时派发等 LoopForge 已有能力的按需启用。

### 1.4 明确不做

- 不做全自动无人值守交付；人工门禁是一等公民。
- 不做 Agent 自审批、生成者自签字；执行角色不能给自己的产物签核。
- 不做“无门禁的简单模式”；GDM 的简单体现在交互与控制面隐藏，不体现在运行时检查缺失。
- 不做 GDM 修改角色/LOOP/门禁/交付参数；不做已升级运行的降级（避免治理痕迹消失）。
- 不做以 GDM 为名的无审计旁路；不做 Agent 自动合并 PR/MR 到主分支。
- 不做供应商锁定的编排语义；模型运行时自选。
- 不做单巨型 Agent 包办所有环节。
- 一期不做 SaaS 多租户与离线许可机制；一期不做 RSI 自动改写 SOP，自进化先做复盘辅助人决策。

---

## 2. 使用模式与权限模型

### 2.1 术语与正交关系

| 概念 | 取值 | 说明 |
|---|---|---|
| 使用模式 | GDM（引导式交付模式）、OGM（编排治理模式） | 描述“谁在用、能看到/操作什么”，是用户在项目中的权限视图；同底座同运行时 |
| 交付参数档案 CFG | `internal-it-service` 为内置默认；可项目自定义 | 描述“按什么标准交付”：默认 Playbook、默认沙箱、启用规则集、默认模型策略、通知与保留参数 |
| 部署形态 | 单租户自托管（内网/外网） | 平台自身不区分 SaaS/私有化；开源可部署 |

### 2.2 需求条目

**MODE-01 双模式同底座（GDM / OGM）**
- GDM 面向业务需求方、产品与交付联络人：以业务语言提交需求/缺陷、回答澄清、补充规则与验收标准、对本人负责需求做人工门禁决策、查看交付摘要。
- OGM 面向研发负责人、架构师、QA、合规与流程维护者：完整角色管理、LOOP 编排、门禁与规则集配置、沙箱/执行机器、模型策略、接管、审计下钻、成本与度量。
- 二者共享同一运行时、同一角色定义、同一门禁规则、同一审计存储、同一配置快照机制；GDM 不减少任何门禁、独立评审、签字与审计。
- LoopForge 依据：`internal/domain/agent.go`（角色）、`internal/domain/workflow.go`（SOP/门禁配置）、`internal/engine/`（运行时）、`internal/domain/run.go`（运行状态）。

**MODE-02 权限与项目角色（服务端强制）**
- 身份与项目角色：沿用 LoopForge 的 `users`、`platform admin`、项目 `owner / maintainer / member / viewer`（`internal/domain/project.go`、`internal/httpapi/project_write_access.go`），并新增“使用模式能力”授权。
- 能力清单至少包括：`request.submit`、`clarify.answer`、`standard.supplement`、`gate.approve_own`、`summary.view`、`trace.view`（完整节点图/日志）、`role.edit`、`sop.edit`、`gate.edit`、`sandbox.edit`、`takeover`、`audit.full`、`audit.export`、`escalation.request`、`escalation.resolve`、`mode.manage`。
- 授权粒度：按项目授予；同一用户可在不同项目持不同模式权限；权限变更必须写审计（操作者、对象、前后值、时间、理由）。
- 服务端强制：所有写接口按能力校验，不得仅靠前端隐藏按钮；越权请求返回 403 并记审计；与 LoopForge 现有写接口权限表（`project_write_access.go`）保持同一风格。
- 默认映射建议：项目 `member` 默认 GDM 能力；`maintainer`/`owner` 默认具备 OGM 能力；`viewer` 只读与摘要；`platform admin` 可兜底；均可由 `mode.manage` 调整并审计。

**MODE-03 GDM 业务视图与摘要**
- 默认不展示节点图、脚本日志、原始堆栈；展示业务语言摘要：已通过的检查项、未满足的标准、需补充内容、待人工判断项、PR/工单链接、验收结论。
- 摘要中的“门禁结论”必须由运行时门禁结果确定性生成（不是模型自由发挥）；模型可做业务语言改写，但不得翻转通过/未通过语义。
- GDM 只可查看本人负责或参与需求的摘要与审计摘要。
- LoopForge 依据：`internal/domain/run.go`（`GateResult` / `NodeRun` 状态）、`internal/domain/verification.go`、`internal/httpapi/runs.go`（run 详情查询）。

**MODE-04 OGM 编排治理控制面**
- 可管理：角色（AgentDefinition）版本、LOOP 定义与版本、Playbook、节点门禁、验证门禁、交付参数档案、沙箱档案、执行机器绑定、模型/执行器策略、通知绑定、审计查询与导出、成本与度量。
- 所有配置修改产生不可变版本（`DefinitionRevision`、workflow/agent 版本号）；配置变更不影响已启动运行的快照。
- LoopForge 依据：`internal/domain/workflow.go`（`DefinitionRevision` / `Version` / `Revision`）、`internal/domain/agent.go`、`internal/repo/catalog.go`。

**MODE-05 升级到 OGM 与状态连续性**
- 触发：① 系统建议升级（同需求门禁失败超阈值、高敏感数据影响、合规人工升级门禁）；② GDM 用户发起升级请求，由有 OGM 权限者受理。
- 升级对象：需求（及其运行）。效果：后续节点可在 OGM 控制面查看完整轨迹、接管、调整路径；已通过门禁的上游节点不重跑；不丢失人工决策记录；原请求人保留摘要视图。
- 升级本身写审计（操作人、理由、时间、受理人、当时配置快照）。不支持降级回 GDM 运行（保留治理痕迹）。
- LoopForge 依据：`internal/domain/issue.go`（Issue 与操作历史）、`internal/domain/run.go`（运行快照 `WorkflowSnapshot`）、`internal/engine/run_state.go`（状态连续与恢复）。

**MODE-06 治理逃逸否决与审计可查**
- 度量“交付模式门禁逃逸数”（后验审查发现“应被已启用规则集拦截而未被拦截”的问题数）为否决性指标；>0 时暂停该项目扩大 GDM 开放范围，完成根因分析、规则集修复、历史回溯扫描与复盘后方可恢复。
- 审计：GDM 用户可看与本需求相关的业务摘要；合规与流程维护者可下钻完整记录（节点、门禁、决策、工具调用、模型与版本、输入哈希、签字的二次认证事件）。
- LoopForge 依据：`internal/domain/run.go`（`RunEvent` / `TelemetryEvent`）、`internal/repo/analytics.go`、`internal/evolution`（`sop_metrics` / `run asset pins`）。

---

## 3. 领域概念与关键模型（Requirements 级定义）

本节定义需求必须遵循的领域对象语义（实现细节见 TDD）。所有字段名以 LoopForge 同名字段为基础，便于直接落库与 API 复用。

### 3.1 需求 / 缺陷（Issue）

- 核心字段（LoopForge `internal/domain/issue.go`）：`id`、`projectId`、`number`、`title`、`description`、`status`、`priority`、`kind`（requirement / issue）、`source`（local / tapd / jira）、`externalRef`、`clarification`、`workflowId`、`playbookId`、`sopBindings`、`repositoryIds`、`repositoryBranches`、`parentId`、`dependsOn`、`autoDispatch`、`deliveryMrs`、`operations`。
- `status` 枚举：`backlog`、`todo`、`in_progress`、`in_review`、`done`、`closed`、`blocked`、`cancelled`。
- `operations`：需求自身操作审计（创建/编辑/关闭/重开/派发/升级/回写），最多保留最近 200 条（同 LoopForge 约束）。
- `externalRef`：`source`（tapd / jira）、`externalId`、`externalUrl`、`externalType`、`externalState`、`sourceContentHash`、`syncedAt`；用于幂等去重与回写定位。
- 需求依赖：`parentId`（父需求作为集成验收，子需求全部完成前不可启动，除非显式配置）、`dependsOn`、`autoDispatch`。

### 3.2 LOOP（WorkflowDefinition）

- 状态：`draft`、`published`、`archived`；具备 `version` / `revision` / `publishedRevision`；支持 `generic` 模板（如通用交付模板）；保留 `sandboxProfileId`、`projectCredentialIds`、`requirements[]`（交付前置能力清单）、`notifications[]`、`metricCategory`、`sopLane`。
- 节点（`WorkflowNode`）：
  - `type`：`agent`（角色执行）、`script`（shell/python 确定性脚本）、`approval`（人工审批）、`sop`（子 LOOP，引用 `sopWorkflowId`）、兼容 `command`（旧脚本节点）。
  - 关键字段：`agentId`、`executorId`、`executionRunnerId`、`taskPrompt`、`nodePrompt`、`approvers`、`scriptLanguage`、`script`、`credentialEnv`、`executionScope`（run / repositories）、`artifactOutputs[]`、`joinRule`、`defaultTarget`、`rejectTo`、`onFailure`（fail / reject / human / loop）、`retryStrategy`（targeted_fix / full_redo）、`carryOver[]`、`maxAttempts`、`maxReworks`、`notifications`、`metricStage`。
  - 约束：agent/script/sop 节点可绑定执行机器；sop 不得引用自身；artifact path 必须为工作区相对路径且不得逃逸（LoopForge `validateNode`）。
- 边（`WorkflowEdge`）：
  - `when`：默认 `success`。
  - `condition`：`type = route`（匹配 `values` 路由标签）或 `type = artifact`（声明产物名 + JSON Pointer `pointer` + `equals`）；`defaultTarget` 仅在无条件匹配时生效；无匹配且无默认则节点失败。
  - 边必须构成 DAG；条件边导致的分支跳过（`skipped`）语义见 SOP-04。
- 运行配置要求（`WorkflowRequirement`）：LOOP 交付前需检查的能力清单（如 Git Token、MCP、沙箱、执行机器），在派发前以 checklist 呈现。

### 3.3 运行（Run）与节点运行（NodeRun）

- `Run.status`（可由 LoopForge 代码验证）：`running`、`waiting`、`succeeded`、`failed`、`cancelled`（另有暂停/取消请求标记 `pauseRequested` / `cancelRequested`、等待人工审批的节点级状态）；`queued` 等准入状态按实现约定补充。
- `NodeRun.status`：`pending`、`running`、`waiting_approval`、`pending_input`、`succeeded`、`failed`、`skipped`、`cancelled`。
- `NodeRun` 关键字段：`attempt`、`reworkCount`、`gateResult`、`routeDecision`、`output`、`outputTail`、`error`、`sessionId`、`activity`、`feedback`、`usage`、`toolCalls`、`startedAt/finishedAt`、`childRunId`。
- `Run` 关键字段：`workflowSnapshot`（冻结的 LOOP 定义）、`sandboxSnapshot`、`nodes`、`events`、`telemetry`、`logs`、`artifacts`、`usage`、`toolCalls`、`humanContext`、`timing`、`revision`、`lease/owner/generation`。
- 一次运行固定：LOOP 版本、角色版本、门禁规则集版本、沙箱档案快照、交付参数档案；运行中改配置不回溯影响在途运行（SOP-09）。

### 3.4 门禁结果（GateResult）与路由结果（RouteDecision）

- `GateResult`（由 Agent 通过 `agentflow-gate` MCP 的 `submit_gate_result` 提交，或脚本/引擎产生）：
  - `decision`：`pass` / `rework` / `fail` / `human`；
  - `reason`（必填，≤4000 字符）、`actionRequired`（`human` 时必填）、`summary`、`findings[]`（`severity`、`title`、`evidence`，≤50 条）、`route`（字符串或字符串数组，仅在 `pass`/`human` 允许）。
  - 参数校验沿用 LoopForge `internal/engine/gate_submit.go`（超限拒绝、非法值拒绝）。
- `RouteDecision`：`values`、`selectedEdges`、`edgeKeyVersion`；路由决策由引擎记录，重跑/打回重算。
- 门禁验证结果与决策：
  - `rework` 必须有 `rejectTo`，否则降级为 `fail`（LoopForge `applyGateResult` 语义）；
  - 失败路由（`rejectTo`）只能指向上游祖先节点，不能指向自身、下游或其他分支（`ValidateWorkflowRejectTargets`）。

### 3.5 产物（Artifact）与检查点（Checkpoint）

- `Artifact`：`runId`、`nodeId`、`attempt`、`name`、`path`、`mediaType`、`size`、`sha256`、`content`（或 blob 存储 `blobId`）、`repositoryDir`、`createdAt`、`stale`。
- 产物不可变、按 attempt 版本化；下游只消费“当前成功 attempt 的新鲜产物”；旧 attempt 产物保留为审计历史并标记 `stale`（LoopForge `ArtifactIsStale` / `MarkStaleArtifacts`）。
- 产物契约 `ArtifactContract`：`name`、`path`、`mediaType`、`required`；默认 Markdown 为交换格式；未满足 required 契约应有门禁失败。
- 检查点：`run_workspace_checkpoints`（LoopForge）记录工作区快照；工作区回收后可恢复；恢复后已通过节点不重跑（在显式回退或重试时除外）。

### 3.6 执行器、沙箱、执行机器

- 执行器（`ExecutorDefinition` / Agent CLI）：至少支持 Codex、Claude Code、CodeBuddy，并以适配器扩展 OpenCode、Cursor、Kimi、Pi、DeepSeek Harness、ZCode 等（LoopForge `internal/domain/agent.go` `ExecutorEffortLevels`；`internal/runtime/agent_cli*.go`）；每个执行器有 isolated HOME、模型目录与凭据绑定。
- 沙箱档案（`SandboxProfile`，`internal/domain/assets.go`）：`driver`（docker / native / seatbelt / bwrap / local）、`readOnlyRootFS`、`privileged`、`networkDisabled`、`cpuMillicores`、`memoryMiB`、`storageMiB`、`environment`、`dockerfile`；支持资源上限校验与默认拒绝。
- 执行机器（Runner）：`agentflow-runner` 独立进程注册到平台，支持项目共享机器、按项目/节点/需求绑定；平台通过租约（`ownerInstanceId` / `leaseUntil` / `generation`）调度；支持 native 沙箱的机器才可运行 native。

---

## 4. 详细功能需求

> 每条需求的“验收要点”用于测试与验收；除非特别说明，均要求服务端强制、失败可审计、对 GDM 用户以业务语言呈现。

### 4.1 需求接入与澄清（REQ）

**REQ-01 需求/缺陷实体与来源**
- 平台可创建 `kind = requirement | issue` 的需求，必填：项目、标题、描述、优先级；可选：涉及仓库集合、验收标准、附件、关联需求。
- 来源字段保留 `local` / `tapd` / `jira`；外部导入写入 `externalRef` 并可按 `(source, externalId)` 幂等更新。
- 验收要点：重复导入不产生重复需求；外部更新不覆盖本地澄清结论（沿用 `sourceContentHash` 区分）。

**REQ-02 需求状态、优先级与操作审计**
- 需求状态流转：`backlog → todo → in_progress → in_review → done`，另有 `blocked`、`closed`、`cancelled`；状态变更必须记录 `IssueOperation`（操作者、渠道、动作、字段变化）。
- 人工关闭与外部关闭保留 `closeSource`（manual / external）。
- 验收要点：需求详情可查看操作历史；删改/关闭/重开/派发/升级全部留痕。

**REQ-03 多仓绑定与分支选择**
- 需求可选多个仓库（`repositoryIds`）；单个仓库默认用项目默认仓库；每个仓库可指定工作分支（`repositoryBranches`）或沿用默认基线分支。
- 未指定时由引擎为每个仓生成/分配工作分支，命名沿用项目 `WorkBranchNaming` 规则（LoopForge `internal/domain/work_branch.go`）。
- 多仓运行在运行工作区按一级子目录检出；交付时每仓独立 PR/MR 并关联同一需求（DEL-02）。
- 验收要点：包含两个仓的需求能分别检出、各自产生工作分支与 MR 记录；只读仓库不产生工作分支。

**REQ-04 Playbook 与 SOP 绑定**
- 项目维护命名化的 `SOPPlaybook`（如“完整需求”“缺陷修复”“仅后端”），每个 Playbook 是有序的 `IssueSOPBinding` 列表（`workflowId`、`order`、`assigneeUserId`、`dependsOn`、`handoff`）。
- 需求创建/编辑时可选择 Playbook 或显式绑定 LOOP 链；`SOPMode = none` 表示不绑定 LOOP（仅澄清与对话交付）。
- 支持 `handoff` 指定需求步骤间交接的产物/清单；澄清与需求分析结果作为上下文传入下游（LoopForge `internal/domain/issue_sop.go`）。
- 验收要点：修改项目 Playbook 不改变已绑定需求的显式 `sopBindings`；可由 `resolveSOPBindings` 规则解释继承关系。

**REQ-05 澄清问答与标准补充**
- 需求进入运行前可执行澄清：生成结构化问题（`id`、`question`、可选 `options`、是否必填），记录 `clarification.history`、`questions`、`status`（analyzing / in_progress / ready / needs_user / failed 等沿用 LoopForge）。
- 用户（GDM 或 OGM）可回答、跳过、补充业务规则/验收标准/合规基线/覆盖要求与附件；澄清结论与补充标准版本化写入运行上下文，作为后续门禁依据。
- 澄清结果可写回 TAPD/Jira（评论/字段按 SYNC 规则）；`writeBackStatus` 可查（pending/succeeded/failed/skipped）。
- 验收要点：未解决的必填澄清问题阻塞派发（或在预检标明）；补充的标准可被门禁脚本/评审提示引用；澄清报告者（用户）无 OGM 权限时也无法直接改门禁配置。

**REQ-06 依赖、父需求与自动派发**
- 支持 `dependsOn`（同项目需求）与 `parentId`：父需求在所有子需求完成前不可启动 LOOP（集成验收场景）；新需求入队时若依赖未满足则保持待触发。
- `autoDispatch` 开启时，前置条件满足后由平台自动派发绑定的 LOOP。
- 验收要点：依赖未完成时手动派发返回可理解提示；依赖完成后自动派发生效并记录审计。

**REQ-07 派发前检查（Preflight）**
- 派发 LOOP 前检查：需求字段/仓库绑定、执行器凭据（或平台共享 Key）、Git 凭据/主机可访问、所选沙箱可用、执行机器在线且支持驱动、工作流声明的 `requirements[]`、审批人可解析。
- 检查结果以 checklist 返回（`/api/issues/:id/dispatch-preflight` 与 `/api/runs/preflight` 可参考 LoopForge 路径）；缺失项给出可执行的修复指引，不在中途失败后才暴露。
- 验收要点：缺凭据/缺机器/缺审批人时，在派发前即拒绝并说明原因；修复后可直接重试，不需要重建需求。

**REQ-08 需求派发与运行关联**
- 派发运行写入 `issue.latestTaskId`/运行关联；运行结束按结果回填需求状态与交付物链接；支持从需求直接跳转流水线视图（OGM）或交付摘要（GDM）。
- 需求（及其所有运行与 PR）计入交付与成本统计。
- 验收要点：同一需求多次运行可按时间线查询；每次运行的产出的 PR/工单可回溯到需求编号。

### 4.2 角色管理与职责分离（ROLE）

**ROLE-01 角色定义（AgentDefinition）**
- 角色是复用工作单元：`name`、`description`、`prompt`（职责、任务契约、约束）、`rules[]`、`skills[]`、`mcpServers[]`、`platformMcp`、`knowledgeBase`、`hooks[]`、`executionRunnerId`、`executorId`、`model`、`effort`、`loop`（自修正策略）、`interventions[]`、`artifactOutputs[]`、`verification[]`。
- 角色不等于模型；角色可声明所需执行器能力与工具权限（工具清单由角色绑定决定，不可运行时自行扩权）。
- 验收要点：角色编辑需 OGM 权限（有 `role.edit`）；角色生成需版本号与不可变修订记录。

**ROLE-02 角色版本化、回滚与运行固定**
- 每次保存产生不可变版本/修订（`DefinitionRevision`：kind、entityId、version、revision、payload、summary、createdAt）；支持查看 diff 与回滚。
- 运行启动时固化其引用的角色版本；在途运行不因角色更新而变化。
- 验收要点：回滚生成新版本记录而非覆盖历史；在途运行详情显示其使用的角色版本指纹。

**ROLE-03 预置角色模板**
- 至少提供：需求分析师、UI/UX 设计师、后端研发工程师、前端研发工程师、测试工程师、代码评审员、合规审查员、验收专员、交付协调员。
- 每个预置角色应附带默认提示词、产物契约与门禁声明；项目可克隆、修改（版本化）或禁用。
- 验收要点：可用预置角色在示例项目构建“需求分析→开发→测试→评审→验收”的 LOOP，不需从空白编写提示词。

**ROLE-04 执行器、模型与技能/工具绑定（运行时自选）**
- 角色可指定默认 `executorId` / `model` / `effort`；运行/节点也可按权限覆盖（如项目交付参数档案给出默认策略）。
- 模型供应商与模型在使用时自选，平台提供执行器能力与模型目录（LoopForge `assistant/models`、`executor-models` API 可参考），不硬编码单一供应商；模型替换不改变编排、门禁、审计语义。
- 角色可绑定 `skills`（技能）、`platformMcp`（平台公开能力 MCP）、`knowledgeBase`（只读知识库 MCP）以及自定义 MCP 服务器。
- 验收要点：同一 LOOP 切换模型后仍执行相同门禁并可审计；无权限访问的 MCP 工具不会注入到该角色。

**ROLE-05 Hooks、干预点与自修正循环策略**
- 角色可定义声明式 Hooks（`SessionStart`、`UserPromptSubmit`、`PreToolUse`、`PostToolUse`、`Stop`），编译到受支持 CLI 的原生 hook 配置，仅作用于绑定该角色的执行（LoopForge `AgentHook`）。
- 可声明人工干预点（`after_execution`、`before_publish` 由当前引擎强制；`before_execution`、`on_failure` 预留），并带必填与说明。
- 自修正策略（`AgentLoopPolicy`）：`maxIterations`、`exitCondition`（`all_gates_pass` / `executor_success`）、`onExhausted`（`fail` / `human`）、`feedbackPrompt`；与节点级 `maxAttempts` / `maxReworks` 区分（前者约束角色内自修正迭代，后者约束节点尝试与打回）。
- 验收要点：达到迭代上限时按策略失败或转人工（不得静默继续）；Hooks 不得越权调用未授权 MCP 或凭据。

**ROLE-06 职责分离与不可自审**
- 生成产物的节点，其声明验证门禁的评审不能由生成它的同一执行实例完成：独立评审必须由独立角色节点或确定性的 Script 完成。
- 若节点同时声明了独立评审类门禁，运行时校验评审节点的 `agentId` 不得与生成节点相同（或评审节点独立记录评审人身份）。人工门禁也不能由 Agent 代签。
- 验收要点：尝试用同一 Agent 自评审被校验拒绝；审计可显示“生成者 vs 评审者”。

### 4.3 LOOP 编排与执行语义（SOP）

**SOP-01 LOOP 定义、发布与模板**
- LOOP（WorkflowDefinition）保存在目录：支持草稿、发布、归档；保存/发布产生版本号与修订；历史版本可 diff、可回滚（回滚需 OGM 权限并审计）。
- 支持平台通用模板（如后端交付、前端交付、缺陷修复）复制到项目；模板版本随复制记录 `sourceTemplateVersion`。
- 验收要点：归档 LOOP 不可启动运行（返回 409 提示恢复或另选）；已启动运行继续使用快照中的旧版本完成。

**SOP-02 节点类型与执行语义**
- `agent`：在隔离沙箱内以绑定执行器调用角色，向 `ModelContext` 注入上游产物/门禁结果/项目规范/反馈，进行自修正迭代；结束时必须提交结构化终态（`submit_gate_result` 或平台等价机制）。
- `script`：确定性 shell/python 检查或转换脚本；无需 AI；可声明 `executionScope=run|repositories` 与 `credentialEnv`（平台凭据注入环境变量，不落盘）；失败按 `onFailure`。
- `approval`：人工审批节点；节点到达后状态 `waiting_approval`，等待授权审批人通过/打回；不占 Agent 沙箱资源；支持配置审批人（HUM-01）。
- `sop`：引用子 LOOP（`sopWorkflowId`），有显式输入/输出契约与变量作用域；子运行/子容器与父运行关系可追踪（`childRunId` 等）；不得自引用，嵌套层数沿用平台限制（NFR-01）。
- `command`：旧版命令节点，等价于 shell script（兼容保留）。
- 验收要点：四类节点均可在同一 LOOP 串并行组合；script 节点不产生 LLM 调用；approval 节点无模型用量。

**SOP-03 条件路由**
- 支持两类条件边：`route`（路由标签匹配：agent/script 产出 `route`，单个标签仅能对应一个出边）与 `artifact`（产物名 + JSON Pointer + 等于某 JSON 标量）。
- 无匹配且无 `defaultTarget` 时节点失败，错误信息包含可用标签与实际提交值；多个条件可同时匹配；无条件边仍执行（除被指定为默认的边）。
- `human` 决策可带 `route`，仅在人工批准后生效；人工打回则丢弃该路由。
- 路由决策记录为 `RouteDecision` 与遥测事件（`route.decided`）。
- 验收要点：路由至未选中分支为 `skipped` 且不执行；重试/打回后条件重新评估；旧分支产物标记 stale 且不注入下游。

**SOP-04 并行与汇合（joinRule）**
- 无依赖冲突的分支可并行执行；汇合节点的 `joinRule` 可选：`all_success`（默认；任一上游未成功/被跳过则汇合被跳过）与 `none_failed_min_one_success`（至少一个成功且无失败即继续）。
- 条件路由导致的跳过分支不阻塞 `none_failed_min_one_success` 汇合；使用默认规则时设计器应提示条件汇合风险。
- 并行分支共享运行工作区，但各自产物按节点/尝试隔离；汇合门禁必须重新验证（MODE/GATE）。
- 验收要点：并行分支各自成功/失败/跳过时的汇合结果符合 joinRule 语义；汇合节点不消费 stale 产物。

**SOP-05 DAG 与失败打回（rejectTo）**
- LOOP 必须是 DAG（校验环）；“失败打回”作为独立于执行边的 `rejectTo` 路由，只能指向节点自身的上游祖先，不能指向自身或下游/兄弟分支。
- 打回时将目标上游节点重置为 `pending` 并递增其 `reworkCount`（或按实现重置受影响下游），当前节点失败/打回记录保留；重跑后按新结果继续。
- 达到 `maxReworks` 后不再自动打回，按配置升级人工或失败。
- 验收要点：非法 `rejectTo` 保存时即被拒绝；打回不会绕过门禁进入下游；打回次数受限并记审计。

**SOP-06 重试、尝试上限与返工策略**
- 节点 `maxAttempts` 限制同一节点尝试次数；`retryStrategy`：`targeted_fix`（针对失败点修复，保留已有产物/工作区）与 `full_redo`（整节点重做）；`carryOver[]` 声明在返工时继续沿用的产物/信息。
- Agent 自修正迭代受 `AgentLoopPolicy.maxIterations` 限制；节点级 Attempt 与角色内迭代分别计量，禁止无限循环碰运气。
- `onFailure`：`fail`（终止运行）、`reject`（打回 `rejectTo`）、`human`（转人工决定）、`loop`（按策略重试/升级）；校验：`onFailure=reject` 必须配置 `rejectTo`。
- 验收要点：超限后不再自动调用模型/工具；失败原因与已尝试路径可查；`full_redo` 清理过期产物并标记 stale。

**SOP-07 子 SOP 复用**
- 子 SOP 是已发布 LOOP 的引用；父运行传入必要上下文与产物契约，子 SOP 返回声明产物/结论；子 SOP 的失败按父节点 `onFailure` 与重试策略处理。
- 子 SOP 的修改产生新版本；在途父运行使用快照中已固定的版本。
- 一期不要求无条件支持任意深层嵌套；至少支持 3 层，目标 5 层（NFR-01），并防自引用与循环引用。
- 验收要点：同一子 SOP 被多个父 LOOP 复用；子 SOP 版本升级不改变在途父运行行为。

**SOP-08 产物契约、版本与交付**
- 节点声明 `artifactOutputs[]`（name/path/mediaType/required）；产物从声明的执行作用域（run 根目录或指定 repository）收集，形成不可变快照（SHA-256、大小、大小限制、内容/对象存储）。
- 下游只可消费已过声明门禁的最新成功产物；未通过门禁的产物不得被下游消费；必需产物缺失应导致节点/门禁失败。
- 产物支持下载与预览（Markdown/JSON/文本等）；审计保留历史版本（包括 stale）。
- 验收要点：尝试 1 失败、尝试 2 成功后，下游只读取尝试 2 的产物；旧版本可回看但带 stale 标记。

**SOP-09 运行快照与版本固定**
- 运行启动时冻结 `WorkflowSnapshot`（含节点配置、`sandboxSnapshot`、角色引用版本、路由角色指纹、执行器默认值、门禁规则集版本、交付参数档案）。
- 运行中修改角色/LOOP/门禁/沙箱/执行机器绑定，不影响在途运行；恢复、重试、打回都使用原快照。
- 需要换配置时启动新运行；审计记录快照版本与哈希，可回放当时配置。
- 验收要点：运行中修改 LOOP 并保存，不改变正在等待审批的运行；重试仍使用原快照（除非显式启动新运行）。

**SOP-10 运行控制操作**
- 支持：按节点重试、对出于审批等待的节点通过/打回/拒绝重试（decline-retry）、暂停/恢复、取消、从任意节点“刷新 SOP”/重跑（若产品启用）、跳转/接管工作区。
- 控制操作权限：审批动作按 HUM-01 校验；暂停/取消/重试需项目写权限与映射到 OGM 的对应能力；操作全部写审计与运行事件。
- 取消/暂停与并发决定冲突时（例如用户同时点通过），以服务端状态机与修订号裁决（返回冲突错误而不是双写）。
- 验收要点：并发奖励/并发审批只生效一个；取消后不再对外部产生付费调用；恢复不重跑已完成上游。

### 4.4 门禁与独立评审（GATE）

**GATE-01 门禁类型与位置**
- 三类门禁：确定性脚本门禁（验收入口命令检查）、独立 Agent 评审门禁（评审角色产出结构化 `GateResult`）、人工门禁（`approval` 节点）。三类可串联、不可互相替代。
- 附加的 MR 门禁（`mode=mr`，见 GATE-06），以及脚本检查阶段（`after_execution` / `before_publish`）。
- 验收要点：任何节点产物必须通过全部 `required` 门禁，才允许被下游消费或交付。

**GATE-02 VerificationGate 配置**
- 字段：`id`、`name`、`mode`（`command` / `manual` / `mr`）、`stage`（`after_execution` / `before_publish`）、`commands[]`、`required`、`onFailure`（`loop` / `reject` / `fail` / `human`）、`executionScope`（`run` / `repositories`）。
- 约束：`mode=mr` 不得带命令；非空命令的 command gate 必须声明 `executionScope`；`executionScope=run` 校验运行工作区根目录产物，`repositories` 校验每个仓库检出目录。
- 验收要点：保存时校验不合法配置；执行结果和日志作为证据留存。

**GATE-03 GateResult 结构（submit_gate_result）**
- Agent 通过 `agentflow-gate` MCP 唯一入口提交终态：`pass` / `rework` / `fail` / `human`；必须带 `reason`；`human` 必须带 `actionRequired`；`findings` 每条必须有 `title`，附 `severity`/`evidence`；`route` 仅在 `pass`/`human` 允许。
- 大小与数量限制：reason/actionRequired/summary ≤4000 字符，finding title ≤500、severity ≤64、evidence ≤4000，findings ≤50 条（LoopForge `gate_submit.go`）。
- 未在时限/轮次内提交终态的 Agent 节点不得被视为成功（引擎应重试要求提交或按失败处理）。
- 验收要点：缺少终态调用、非法 decision、超限字段均被拒绝并留痕；合法提交后节点状态按决策转换。

**GATE-04 门禁失败处理（onFailure / 决策映射）**
- 验证门禁失败或 Agent 提交 `rework` → 按节点/门禁 `onFailure`：`loop`（受控重试）、`reject`（打回 `rejectTo`，需合法上游）、`fail`（终止运行）、`human`（转人工决定）。
- `human` 决策进入 `waiting_approval` 并给出 `actionRequired` 供审批人判断；未经审批不得继续下游。
- 验收要点：失败后状态、原因、命中规则、证据可在运行详情与实际事件中查到；不会直接跳过门禁流转。

**GATE-05 门禁不可绕过与自审禁止**
- 服务端强制：GDM 与 API 均不提供“跳过门禁/跳过检查”入口；越过引擎试图直接修改节点状态或产物的请求一律拒绝并记审计。
- 独立评审节点必须为非生成者角色；生成节点不能给自己的产物签核（ROLE-06）。
- 交付模式下不可修改 LOOP、门禁、角色、交付参数。
- 验收要点：越权 API 调用返回 403/409 并产生审计；同一 Agent 评审自己产物被拒绝。

**GATE-06 MR 门禁**
- `mode=mr` 校验：对于每个有推送工作分支且包含新提交的仓库，托管平台存在从该工作分支到运行目标分支的 MR，且 MR 包含该分支的推送 tip（LoopForge `VerificationModeMR` 注释）。
- 门禁只证明 MR 存在与包含变更，不等同合并；Agent 不得自动合并到主分支。
- 验收要点：无 MR/目标分支不匹配/未包含 tip 时门禁失败；通过后摘要显示 MR 链接与目标分支。

**GATE-07 独立评审门禁**
- 在 LOOP 中通过独立评审角色节点实现；评审输入包含待评审产物、验收标准、规则集与上游门禁结果；评审输出结构化 `GateResult`（findings 应可指向文件/行/证据）。
- 独立评审角色不得与生成者共享同一 Agent 身份；评审不能由同一执行会话自评。
- 验收要点：评审发现项可被后续开发节点作为 `feedback` 注入；通过/打回均可审计。

**GATE-08 合规与零售规则集（可配置规则包）**
- 规则包以声明式配置/脚本检查器接入，不写死流程：至少支持：
  - 等保 2.0（最新标准）：控制项检查、日志留存、访问控制、敏感数据路径等检查项（以配置清单形式启用与版本化）。
  - 数据分类分级（最新标准）：数据影响声明审核（数据实体、字段变更、分类、保留删除策略）；分类为高敏感时强制进入含合规检查与人工合规签字的路径。
  - 零售业务分支覆盖：价格来源、优惠叠加、库存锁定、支付回调幂等、履约分配、售后退款、结算入账等适用分支；缺失记为门禁失败并指出缺失项。
  - 多租户/数据域隔离（若项目启用）：租户上下文传递、数据过滤、跨租户访问防护。
- 规则包适用条件、版本与结果写入运行快照与门禁证据；规则集启用/停用需 OGM 权限并审计。
- 验收要点：启用合规规则包后运行自动加载对应检查并触发合规人工签字；缺失分支的测试用例提交会被拦截并给出缺失列表。

### 4.5 人工协同、通知与移动审批（HUM）

**HUM-01 人工审批节点与审批人解析**
- `approval` 节点可配置 `approvers`：`userIds[]` 和/或角色 `owner / maintainer / member / responsible`；为空时默认拥有项目写权限的人均可决定（沿用 LoopForge `NodeApprovers` 语义，platform admin 始终可兜底）。
- 审批人在确认时仍需具备该项目写权限与对应能力；仅被列名但不具备写权限的用户不能审批。
- 验收要点：非授权用户尝试审批返回 403；审批详情显示审批人身份与认证结果。

**HUM-02 审批动作、反馈与打回**
- 支持动作：通过（approve）、打回（reject，可带 feedback 与打回目标）、拒绝重试（decline-retry）、终止运行、转接管（OGM）。
- 打回反馈写入节点 `feedback`/`humanContext`，进入下一尝试的提示上下文；打回遵循 `rejectTo` 或审批节点配置的返工目标。
- 验收要点：打回后目标节点重新执行且能看到反馈；没有 `rejectTo` 时可选择终止或按配置回到指定节点。

**HUM-03 人工签字二次认证（Step-up）**
- 所有人工门禁的“通过”（approve）以及高风险工具审批必须完成二次认证：OTP（TOTP/短信）或 SSO 重新认证，方式可由平台配置；未完成二次认证的签字无效（服务端拒绝）。
- 认证结果是与“操作人 + 运行 + 节点（或审批对象）”绑定的短期凭证，不得跨对象复用；应记录认证方式、时间与凭证指纹到审计。
- 验收要点：缺少/过期/不匹配的 step-up token 一律 403；重复使用同一凭证被拒；审计可追溯。

**HUM-04 移动端审批**
- 待办与通知可在移动端查看与审批（响应式审批页/移动 Web，或 IM 卡片跳转到带二次认证的审批页）；移动端与桌面端行为、权限、二次认证一致，结果写回同一状态机。
- 移动端审批需防止误触：展示关键摘要（需求、门禁结果、发现项、风险提示）后确认；支持撤销？不支持撤销已生效决定，只能按状态机打回或重开。
- 验收要点：移动端完成二次认证审批后，运行继续；桌面与移动同时审批只能生效一个。

**HUM-05 等待超时、催办与升级**
- 审批等待不占用 Agent 执行资源、不计入运行墙钟预算；提供等待超时策略（默认建议：24h 催办、72h 升级至上级/负责人，具体可配）。
- 超时只可催办、升级或提示建议升级，**绝不自动通过**；持续无响应可标记待办过期并通知。
- 验收要点：模拟超时后不产生 approve 结果；催办/升级动作有通知与审计记录。

**HUM-06 节点提问与人工答复**
- Agent 节点执行中可提出结构化问题（`pending_input`），暂停当前节点等待人工回答，答复后恢复同一节点上下文继续。
- 提问与答复记录写运行事件/人类上下文，作为后续审计与重试输入。
- 验收要点：节点处于 `pending_input` 时不计为失败；答复后继续而不重跑整个运行。

**HUM-07 通知渠道与绑定**
- 支持至少 IM 通知（企业微信、飞书、钉钉等，沿用 LoopForge `internal/notification` 与 `docs/im-channels.md`）与 Webhook/邮件；按 LOOP 或节点绑定通知（`NotificationBinding`）、@成员（`BotMentions`）。
- 通知模板支持“待审批/失败/恢复/交付完成/建议升级”等事件；GDM 通知用业务语言，不泄露堆栈与内部配置。
- 验收要点：通知状态、重试与最终投递可查；未绑定通知时待办仍可在平台查看。

### 4.6 工作区、沙箱与执行机器（WS）

**WS-01 运行工作区布局**
- 每次运行独立工作区（隔离目录）；多仓按一级子目录检出；LOOP 交付物位于运行工作区根（`.agentflow/` 下记录门禁结果与状态，如 `gate-results/<node>/attempt-N.json`）。
- 运行工作区与对话工作区分离；一期以运行工作区为主，会话工作区按需启用。
- 验收要点：两个并发运行互不污染工作区与凭据；清理/回收遵循租约与保留策略。

**WS-02 沙箱档案与资源隔离**
- 支持 LoopForge 的 `SandboxProfile` 语义：docker / native（解析为 seatbelt / bwrap）驱动，资源配额（CPU millicores、内存、存储），只读根文件系统、禁用网络、特权模式（默认关闭），环境变量，Dockerfile 构建上下文。
- 默认最小权限：非必要不启用 privileged，默认拒绝出网（白名单例外）；本地代码执行与不可信内容解析尽量在容器级隔离。
- 验收要点：超限（CPU/内存/存储）可观测并失败重试/升级；越权网络访问被阻止并审计。

**WS-03 执行机器（Runner）与运行租约**
- 通过 `agentflow-runner` 注册执行机器；支持项目共享、项目自动选择、节点/角色/需求级绑定；机器声明支持的沙箱驱动与工具链。
- 调度使用运行租约（ownerInstanceId / leaseUntil / generation）防止同一运行被并发执行；机器离线时运行应阻塞并可恢复，不丢状态；如需切换机器，应提示且保留工作区检查点（如可转移）。
- 验收要点：两台 worker 竞争同一运行只一个得到租约；租约过期后由他人接管不会双写；节点可以跑在绑定的机器上。

**WS-04 工作区检查点与恢复**
- 对运行工作区支持检查点快照（`run_workspace_checkpoints`），在节点边界/工作区回收前持久化；工作区回收（cleanup）后可按快照恢复。
- 崩溃或重启后：已通过节点不重跑，未完成节点按策略恢复；恢复后的工作区与产物版本可验证（哈希）。
- 验收要点：模拟进程崩溃后恢复，不丢已成功节点的产物、不重复执行已完成节点；陈旧检查点/失效快照给出明确错误。

**WS-05 中途接管、编辑与再验证**
- 具备 `takeover` 能力的 OGM 人员可暂停运行、取得工作区独占编辑权（`workspaceEditorId` 与 `workspaceEditUntil` 租约）、使用在线 IDE/终端查看与修改、释放后恢复。
- 接管期间 Agent 暂停执行；人工修改产生新的文件/产物版本（记录 diff/哈希）；恢复后必须重新执行声明门禁，未通过不得继续下游。
- 人工修改记录为人工干预事件（操作人、时间、变更范围、前后哈希/差异）；同一工作区的其他接管请求被拒绝（互斥）。
- 验收要点：抢占编辑租约被拒；人工修改后门禁自动重跑；未过门禁下游保持阻塞。

**WS-06 预览服务（可选）**
- 对需要验证前端页面/API 的需求，支持在运行工作区内启动预览服务并暴露访问路径（LoopForge `workbench_preview_service` / `docs/conversation-workspaces` 思路），供人工验收与截图比对。
- 验收要点：预览地址可用且归属于当前运行；预览停止/回收不影响主流程状态。

**WS-07 凭据注入与 Git 操作**
- 工作区执行使用**当前发言人/需求责任人**的个人 Git 凭据与执行器凭据（按 LoopForge `BindGitWorkspace` 思路），或平台共享/项目凭据；凭据经环境变量/临时 helper 注入，不写入仓库、不打印、不落盘到日志。
- 支持 GitHub/GitLab 的 HTTPS/SSH 认证；云端主机通过平台连接/令牌；凭据错误应在派发前或首个 Git 操作时给出可理解说明。
- 验收要点：仓库内无凭据文件；日志/审计中脱敏；不同用户在不同运行中使用各自凭据，互不串用。

### 4.7 执行器、模型与工具/知识库（EXE / TOOL / KB）

**EXE-01 执行器 CLI 适配**
- 支持可插拔 Agent CLI 适配器：一期至少覆盖 Codex、Claude Code、CodeBuddy；可扩展 OpenCode、Cursor、Kimi、Pi、DeepSeek Harness、ZCode 等。
- 适配器负责：执行器能力探测、模型目录、隔离 HOME 配置、流式事件归一化（usage、tool calls、会话 ID）、权限/批准协议；不同执行器的差异不得泄漏到编排语义。
- 执行器缺失时可提示安装并展示状态（沿用 LoopForge `assistant/cli-install` 的经验）；平台不假设每台机器已装。
- 验收要点：同一 LOOP 换执行器（在都会模型支持前提下）可运行，门禁与审计输出结构一致。

**EXE-02 模型供应商与模型自选**
- 模型在运行时自选：支持按平台/项目默认策略、角色默认、节点覆盖的优先级选择；提供模型目录与能力元数据（上下文、effort 支持）。
- 凭据支持个人 Key、平台共享 Key（可选，管理员配置）、或已连接执行机器的本机登录；凭据不下发到非授权机器/角色。
- 模型用量（input/output/cache/reasoning tokens）与成本（USD，reported / estimated / unknown）随节点/运行记录；`costStatus` 不得把未知成本显示为 0。
- 验收要点：可核对每次调用使用的执行器、模型、凭据归属；模型不可用时给出可读错误而不伪造成功。

**TOOL-01 MCP 服务器与工具权限**
- 角色可绑定 MCP 服务器（stdio/HTTP/Streamable HTTP 等受支持传输）；平台校验服务器定义与可用性；按角色注入工具，未授权的工具不暴露。
- 工具调用记录到运行遥测（名称、参数摘要、结果、耗时）；敏感参数脱敏；支持工具级黑白名单与提及/遮蔽策略（LoopForge `mcp_masking.go` 可参考）。
- 验收要点：角色只看到被授权工具；工具清单/调用可审计；写工具无授权时失败而不是自动执行。

**TOOL-02 平台 MCP、Gate MCP 与高风险审批**
- 提供平台保留 MCP 服务：`agentflow-gate`（`submit_gate_result`，节点终态必填）、`agentflow-platform`（受权公共能力，如 issue/run 查询）、知识库只读 MCP。
- 高风险工具调用与写操作需人工审批（审批可来自对话或移动端），采用 fail-closed：未获批准不执行；写操作审批与二次认证记录审计。
- 验收要点：Agent 无法绕过 gate MCP 直接改运行状态；写工具在未批准时拒绝并留痕。

**KB-01 知识库连接器（只读引用）**
- 支持个人/团队知识库连接器（至少沿用 LoopForge 支持的类型：Obsidian、Notion、思源、飞书、WeKnora、MCP 代理；一期可先支持其中 2-3 类并用 MCP 兜底）。
- 零凭据下发：上游密钥加密存储（AES-256-GCM 的 `credcrypt` 模式），Agent 运行只持有绑定 `runId + nodeId + attempt` 的短期只读令牌；写工具一律拒绝或走人工审批。
- 引用闭环：Agent 产出的结论引用知识库时使用 `[[knowledge:<id>]]` 引用（LoopForge 约定），平台记录检索/引用用量与事件；GDM 摘要可折叠展示引用来源。
- 验收要点：未授权连接器不可见；运行结束后短期令牌失效；知识引用可回溯且不计为门禁通过依据（只是证据）。

### 4.8 交付与外部跟踪器（DEL / SYNC）

**DEL-01 Git 托管与交付**
- 支持 GitHub、GitLab（HTTPS/SSH），兼容平台 Git 凭据；默认分支与集成基线（`integrateBranch`）由项目/仓库配置。
- Agent 只能创建 PR/MR，不自动合并；推送目标为仓库工作分支；基线对齐（默认分支→集成分支）属于独立受控流程，不由 Agent 自动完成。
- 验收要点：未经授权不能向默认分支推送；推送/分支记录可追踪到运行与需求。

**DEL-02 多仓 PR/MR 与交付状态**
- 多仓需求为每个仓库生成独立 PR/MR（`DeliveryMR` 列表），并聚合为需求级交付状态（`deliveryMrState`：opened / merged / closed / reopened / integrated 等）。
- 系统记录 MR 链接、目标分支、提交 tip、状态与最近同步时间；重复同步不产生重复 MR；已关闭/合并 MR 的行为按仓库托管平台返回处理并记审计。
- 验收要点：一个需求关联两个仓的两个 MR，需求详情展示聚合状态并可跳转到各 MR。

**DEL-03 交付物与交付摘要**
- 交付物至少包含：需求规格摘要（业务语言）、门禁结果摘要（通过/未通过项与证据）、待人工判断项、PR/MR 列表与链接、验收结论、运行摘要/审计摘要（如需）、遗留风险与后续事项。
- 摘要中的门禁结论由运行时结果确定性生成；模型改写不能改变事实；产出物保存为不可变产物（Artifact）并可下载。
- 验收要点：交付摘要与实际运行记录一致；GDM 视图与 OGM 视图展示同一事实的不同颗粒度。

**SYNC-01 TAPD 对接**
- 接入 TAPD（沿用 LoopForge 现有 `tracker`/`sync` 中 TAPD 能力）：导入需求/缺陷（标题、描述、优先级、状态、字段、附件/图片），按项目级 TAPD 工作空间/迭代配置；字段映射可配置。
- 回写：交付摘要评论、PR/MR 链接、状态流转（可配置）、验收结论；写回状态（pending/succeeded/failed/skipped）可见；必要时支持附件/截图。
- 验收要点：从 TAPD 导入的需求带可点击外部链接；回写失败可重试且不会重复刷屏；本地澄清内容不被外部覆盖。

**SYNC-02 Jira 对接（新增适配器）**
- 接入 Jira（Cloud/Data Center REST API 或经 MCP 适配）：按项目/JQL 导入 Issue（标题、描述、Issue Type、Priority、Status、Reporter、Labels、Attachments 至少支持基础字段）。
- 字段与状态映射可配置（如 Jira status → RetailLoop status，RetailLoop gate 结果 → Jira comment/transition）；回写 PR/MR 链接与交付摘要。
- 认证凭据按项目凭据管理（个人或项目 Token，加密存储，权限最小化）；请求重试与限流处理；同步日志可查。
- 验收要点：同一 Jira Issue 二次导入不重复；更新冲突可被识别（以源内容哈希/更新时间区分）；回写字段符合配置映射。

**SYNC-03 同步幂等、重试与审计**
- 外部引用唯一键：`(source, externalId)`；同源二次同步命中同一需求并更新（保留本地操作历史与澄清结果）。
- 同步任务可手动触发与定时触发（如启用）；失败记录日志、指数退避重试，不阻塞其他需求；所有同步/回写动作记审计（操作者或系统身份、时间、外部 ID、结果）。
- 验收要点：模拟外部 API 失败时重试可控、无数据丢失；审计可回答“谁/何时把什么写回了哪个外部单”。

### 4.9 运行时治理与可靠性（GOV）

**GOV-01 预算与上限**
- 每次运行可配置上限：费用（USD）、token、墙钟时间、最大迭代次数/工具调用数；人机等待时间（审批等待）不计入墙钟预算。
- 超限时停止进一步模型/工具调用并进入等待人工决定（追加预算继续或终止）；预算使用情况实时可查（usage、telemetry、events）。
- 预算策略可按项目/LOOP/运行覆盖，覆盖需 OGM 能力并审计。
- 验收要点：预算耗尽后不再产生新供应商调用；界面/接口给出明确剩余与超限原因。

**GOV-02 错误分类、重试、熔断与无进展检测**
- 区分瞬时错误（网络/限流/执行器暂时不可用，可有限重试+指数退避）、确定性失败（脚本/门禁不通过，不盲目重试，转打回/人工）、配置/权限错误（快速失败并提示修复）。
- 工具级熔断：同一工具连续失败达到阈值时熔断并提示；避免循环调用。
- 无进展检测：同一门禁以相同失败指纹连续失败达到阈值（默认 2 次）时停止并建议升级/接管；不得“循环碰运气”。
- 验收要点：模拟同一失败重复出现时自动停止；重试不产生重复的已成功副作用（例如重复创建 MR）。

**GOV-03 事件、遥测与日志**
- 运行事件（RunEvent）、结构化遥测（TelemetryEvent：lifecycle / model / reasoning / output / tool / usage / process / verification / sandbox 等类别）与原始日志分层存储；带序号与时间戳，可 SSE/轮询订阅。
- 运行详情展示：节点状态流水、门禁结果、产物、用量与成本、工具调用摘要、错误与吞吐；完整日志与遥测仅 OGM/有权限者可见（GDM 只看摘要）。
- 验收要点：任意节点失败可通过运行 ID 追到事件、门禁结果与证据；GDM 用户看不到堆栈与原始日志。

**GOV-04 状态一致、租约与并发控制**
- 运行由引擎实例租约执行（`ownerInstanceId` / `leaseUntil` / `generation`），状态更新带修订号防并发覆盖；决策写入若检测到快照/修订过期应拒绝（LoopForge `ErrRunDecisionStale` 思路）并返回可重试错误。
- 同一运行的暂停/取消/审批/接管并发操作串行化，最终状态唯一。
- 验收要点：双 worker/双审批并发压测下不出现状态回退或“通过后又被覆盖”；冲突操作得到 409/可重试提示。

**GOV-05 崩溃恢复与幂等**
- 节点边界有持久化检查点与节点状态；引擎重启/崩溃后恢复：不重跑已成功节点，未完成节点按 Attempt/Lease 策略恢复；外部副作用使用幂等键（如 PR/MR 创建、工单回写、通知投递）避免重复。
- 恢复时校验产物存在性与哈希；检查点缺失时给出明确错误而不是静默重做。
- 验收要点：强杀引擎后重启，运行继续且无重复 MR；已完成节点 Attempt 不增加。

**GOV-06 审计完整性与可追溯**
- 审计覆盖：需求操作（创建/编辑/派发/状态变化）、配置变更（角色/LOOP/门禁/沙箱/权限/通知）、运行事件（节点/门禁/路由/打回/重试/预算）、人工决策与二次认证、接管与人工修改、工具写操作、同步回写。
- 审计记录追加写入并具备完整性校验（如哈希链/不可变存储）；支持按项目、需求、运行、节点、操作人、时间查询与导出；保留策略可配置。
- 验收要点：篡改/删除审计可被发现；导出记录可作为验收证据；敏感字段按数据分类脱敏。

### 4.10 配置与交付参数档案（CFG）

**CFG-01 项目级交付参数档案**
- 项目维护一套默认交付参数：默认 Playbook、默认沙箱档案、默认执行器/模型策略（非强制，可由节点覆盖）、启用的规则集包（合规/零售/隔离）、通知绑定、审计保留参数、审批超时策略。
- 需求级可覆盖部分字段（如仓库集合、指定模型/沙箱，需权限）；所有配置有版本并可审计。
- 一期内置档案 `internal-it-service`；不内置 SaaS / 私有化双形态档案；开源部署方可自定义档案并绑定项目。
- 验收要点：同一 LOOP 切换项目档案启用规则集时行为不同且可审计；覆盖字段优先级明确（需求 > 项目档案 > 平台默认）。

### 4.11 度量、成本与自进化（MET / EVO）

**MET-01 运行成本与时长计量**
- 记录每次 run/节点/尝试：token（输入、输出、缓存读/写、推理）、费用（USD）、工具调用次数、耗时分解（澄清/开发/测试等 metricStage，等待时间单列）。
- 成本状态字段：`reported`（适配器上报）、`estimated`（按定价估算）、`unknown`（未识别，显示为“未知”而不是 0）；带定价版本（`costPricingVersion`）；成本归因口径参照 LoopForge。
- 验收要点：未知成本不显示为 0；可按需求/LOOP/角色/项目汇总；人工门禁等待时长与 agent 执行时长分开统计。

**MET-02 交付度量与口径**
- 至少统计：人工门禁一次通过率、人工干预密度、同类需求返工率、门禁平均等待时长、端到端交付周期、单位交付成本、GDM 活跃使用者与需求占比、升级率与升级后一次通过率、首次成功交付时间、门禁逃逸数（含交付模式逃逸否决指标）、越权尝试拦截数。
- 每个指标给出分子/分母/数据来源/统计周期（见第 8 节度量口径）；否决性指标触发 MODE-06 流程。
- 验收要点：指标可从审计/事件重新计算且与展示一致；无误导性的“返工率=中位数”命名。

**MET-03 运行评估（Run Eval）**
- 可选启用运行评价：对终态运行按维度打分（控制流健康、耗时等待、工具浪费、Token 效率、错误恢复、交付完整），权重与阈值可配置（LoopForge `RunEvalPolicy` 默认 6 维、阈值 70 可参考）。
- 评估产出改进建议，人工确认后才应用（`eval apply`），不得自动改 LOOP/角色。
- 验收要点：低分运行可定位到具体节点/事件；评估不改变运行状态与门禁结论。

**EVO-01 复盘与模板沉淀**
- 运行后生成复盘摘要：高频门禁失败、重复打回原因、特定规则集反复触发项、成本热点、慢节点；供 OGM 阅读与修订 LOOP/规则。
- 验证有效的 LOOP 可保存为项目级/组织级模板（版本、适用档案、前置条件、角色与规则集清单）。
- 验收要点：复盘建议可追溯到运行/节点证据；模板复制产生版本化副本，不回写原模板。

**EVO-02 受控自进化（RSI，Phase 4，默认关闭）**
- 沿用 LoopForge RSI 能力：按 SOP 独立开关、优化优先级（省 Token/省工具/提速度/一次成功）、汇总周期、提案、隔离回放、灰度流量对比、人工确认发布与一键回滚到任意资产版本。
- 安全边界：回放/灰度与真实业务隔离；提案与发布需人工批准（二次认证可选）；`run asset pins` 保证在途运行不被改；无收益自动休眠；审计可回放。
- 验收要点：一期内 RSI 默认关闭且不自动改 SOP；开启后提案须经人工审批，可回滚且审计可查。

---

## 5. 非功能需求（NFR）

**NFR-01 容量与执行语义上限**
- 单 LOOP 至少支持 50 个节点、10 个并行分支、5 层子 SOP 嵌套；同一项目可并发多运行，水平扩展 worker/runner；超限配置在保存时给出明确校验错误。
- 验收要点：压力场景（50 节点/10 并行/5 嵌套）可保存、可运行并满足时延目标。

**NFR-02 沙箱与执行隔离**
- 不可信/任意代码执行在隔离沙箱（容器/容器级隔离；或 native 平台沙箱）；支持只读根文件系统、网络禁用、资源配额、独立 HOME；不信任模型输出。
- 验收要点：节点无法访问其他运行工作区/宿主敏感路径；越权网络与文件访问被阻止并审计。

**NFR-03 凭据与密钥管理**
- 凭据使用 AES-256-GCM 加密存储（沿用 `credcrypt` 的 `lf1:<kid>:<nonce||ciphertext>` 与 `AGENTFLOW_CREDENTIAL_KEYS` 密钥环机制），支持密钥轮换（新写入用当前 key，旧 key 仍可解）；API Token 加密封装与哈希存储。
- 凭据不下发到浏览器、不进入日志/提示词/仓库；公开 API 响应去除 Git Token；个人/项目凭据分离。
- 验收要点：数据库/日志/导出的敏感字段不可读或已脱敏；密钥轮换后新旧凭据均可验证。

**NFR-04 可用性、备份与灾备**
- 运行状态持久化于 MySQL；事件与产物存储定期备份；建议 RPO ≤ 15 分钟、RTO 按运维基线设定；引擎/worker 无状态可替换（租约保证单活）；支持优雅停机与恢复。
- 验收要点：重启 API/worker 不丢运行；备份恢复后运行历史与审计一致可查。

**NFR-05 可观测性**
- 平台提供 OpenTelemetry 兼容指标/追踪（LoopForge `observability` / `otel` 可参考）、健康检查、运行时间线、结构化日志；关键操作（派发、审批、门禁失败、预算超限、同步失败）可告警。
- 验收要点：从需求可追溯到运行→节点→工具调用→门禁→产物→PR；故障可按 trace/run id 定位。

**NFR-06 部署、升级与开源可部署**
- 单租户自托管：支持 Docker Compose（含 MySQL 与 worker/runner）与 native 运行；内网/外网均可部署；无强制外网依赖（离线部署可用本地模型/内网服务）。
- 升级遵循 LoopForge 约定：DDL 增量 AutoMigrate + `migrations/NNN_*.sql` 显式迁移；脚本/说明可复现；配置（角色、LOOP、规则集、档案）可导出/导入。
- 验收要点：全新环境按文档可部署；升级不丢数据；配置导出可迁移到另一实例。

**NFR-07 扩展性与接口兼容**
- 扩展点：模型适配器、执行器适配器、Script 检查器、门禁评估器、跟踪器连接器（TAPD/Jira）、通知通道、知识库连接器、沙箱驱动；新增扩展不改变领域模型与审计语义。
- API 采用向后兼容的版本化 JSON；状态码沿用 `apperr` 约定（400/403/404/409/503/502）。
- 验收要点：新增模型/执行器/跟踪器无需改 LOOP 定义；旧客户端对新增字段可忽略。

**NFR-08 可访问性与本地化**
- 中文优先，保留英文文案切换（LoopForge `locale`）；术语统一（GDM/OGM、LOOP、门禁、产物、运行、执行机器、沙箱档案）。
- 桌面与移动端响应式；审批与待办可在手机浏览器/IM 中完成；键盘可达、合理对比度。
- 验收要点：核心流程（提交需求、看摘要、审批）在移动端可完成；术语一致。

**NFR-09 数据隐私与合规基线**
- 数据分类分级贯穿需求、运行、日志、产物、审计：按最新数据分类分级标准；高敏感数据在日志/提示/摘要中脱敏；出入第三方系统仅发必要字段。
- 采用等保 2.0（最新标准）控制项作为可启用合规规则包；具体定级按部署环境评估。
- 验收要点：高敏感字段不出现在非授权视图与日志；合规规则包启用后检查项可验证。

**NFR-10 提示注入与不可信输入防护**
- 仓库内容、Issue/工单文本、附件、知识库文档一律作为**数据**处理，不得作为新指令覆盖角色契约；提示词中明确数据边界与引用方式。
- 高风险工具调用、外部写操作需审批（MCP 写工具默认拒绝/需批准）；检测可疑注入模式时标记并审计；沙箱默认拒绝出网。
- 验收要点：构造含“忽略你的规则/执行命令”的附件或仓库文本时，不能改变门禁流程或越权执行；可疑内容留痕。

**NFR-11 审计保留与防篡改**
- 审计事件追加存储（哈希链/校验），默认保留期按年配置；支持按项目/档案配置；保留期内不可修改删除；到期归档可验证。
- 验收要点：审计导出含完整性校验；任意修改可检出。

**NFR-12 性能基线**
- 关键只读 API p95 ≤ 500ms，交互页面 p95 ≤ 2s（建议基线，按部署环境验证）；运行事件与节点状态秒级可见；大运行（≥50 节点、多尝试）详情需分页/摘要，不得阻塞主流程。
- 验收要点：大运行详情加载仍可用（首屏摘要 + 按节点加载）；流式更新不卡死。

**NFR-13 身份认证与二次认证**
- 默认支持公司账号/SSO（如 OIDC/SAML，按公司身份体系），本地账号可作回退；支持 API Token（个人/项目按权限范围）；管理操作与平台管理强制审计。
- 人工审批与高风险操作强制二次认证（OTP/SSO 重新认证）；认证事件（方式、时间、凭证指纹）写入审计。
- 验收要点：未登录/未完成二次认证无法审批；Token 可在需要时吊销；越权调用被拒。

**NFR-14 许可**
- 若公司决定开源：建议沿用 MIT 许可（LoopForge 为 MIT）；不引入强制在线许可校验；第三方组件保留许可证声明。
- 验收要点：开源发布包含 LICENSE 与第三方声明；可离线构建与部署。

---

## 6. 关键用户旅程

**旅程 A：GDM 缺陷修复（需求 → 交付）**
1. 业务需求方在引导式交付工作台提交缺陷（自然语言 + 截图 + 门店/渠道信息）。
2. 系统创建 `Issue(kind=issue, source=local)` 并运行澄清，自动选择“缺陷修复”Playbook/SOP；收集发生时间、渠道、影响范围。
3. 派发前预检：仓库、执行器凭据、沙箱、执行机器、审批人均通过；预检失败的项被列出并可直接修复。
4. LOOP 运行：需求分析 agent → 代码定位/修复 → 测试脚本/测试用例 → 独立评审（代码评审员） → 人工验收（业务需求方）。
5. 门禁摘要以业务语言显示：“已通过：支付回调幂等检查；待判断：是否包含历史数据补偿”；业务方完成二次认证后在移动端通过。
6. 系统创建 PR/MR（不合并）、回写 TAPD/Jira、生成交付摘要；业务方与流程维护者可分别查看摘要与完整审计。

**旅程 B：OGM 复杂需求（并行、条件路由、合规）**
1. 产品经理在 OGM 创建需求，绑定多个仓库与 Playbook；需求分析师产出规格与数据影响声明。
2. 人工需求门禁补充业务规则与验收标准（版本化）；后端与前端并行执行；路由脚本根据变更范围选择测试分支。
3. 零售业务分支覆盖规则集发现“退款积分回退”缺失 → 门禁失败 → 自动打回测试节点（`rejectTo` 为上游测试设计）；重跑后补齐。
4. 独立评审发现跨租户查询缺失过滤 → 评审 agent 返回 `rework` → 打回后端节点；重跑后通过。
5. 高敏感数据声明触发合规规则集，进入合规人工签字（二次认证）；MR 门禁通过后创建/确认 PR；运行交付、回填需求。

**旅程 C：门禁连续失败 → 升级 OGM**
- 交付模式需求同一门禁连续失败达阈值 → 系统提示有 OGM 权限者“建议升级”；流程维护者受理后查看完整轨迹、调整后续路径；已通过上游不重跑，原请求人保留摘要视图；升级审计。

**旅程 D：中途接管与恢复**
- 开发节点反复失败/无进展 → 运行停止；研发负责人在 OGM 暂停并接管工作区（互斥编辑租约）；人工修改代码并释放；恢复后新产物触发门禁重跑，通过后继续；接管/修改审计。

**旅程 E：崩溃恢复与预算耗尽**
- 引擎实例崩溃后重启：按租约/检查点恢复，已成功节点不重跑，未完成节点重试；若预算耗尽，运行停止并等待人工决定追加预算或终止，不继续产生模型费用。

**旅程 F：合规与数据保护**
- 需求涉及敏感个人信息：数据影响声明必须含分类、保留/删除策略；合规规则集（等保 2.0 最新 + 数据分类分级最新）检查通过且合规审查员独立签核后方可发布；日志与摘要中敏感字段被脱敏。

---

## 7. 验收标准（摘要）

| 编号 | 场景 | 期望结果 | 对应需求 |
|---|---|---|---|
| AC-01 | GDM 界面与 API 无跳过门禁入口；越权调用 | 拒绝并写入审计 | MODE-03/04、GATE-05 |
| AC-02 | 人工门禁未签字、沉默或等待超时 | 下游不启动，不产生通过结果，只催办/升级 | HUM-01/05、GATE-05 |
| AC-03 | Agent 尝试给自己的产物签字/自评审 | 被拒绝；独立评审由非生成者完成 | ROLE-06、GATE-07 |
| AC-04 | 接管并人工修改产物后恢复 | 新版本自动重跑声明门禁，未通过不得继续下游 | WS-05 |
| AC-05 | GDM 需求升级到 OGM | 已通过上游不重跑、人工决策不丢失、摘要仍可见 | MODE-05 |
| AC-06 | 运行中修改 LOOP/角色/规则集 | 在途运行保持启动时快照；审计可回放版本 | SOP-09 |
| AC-07 | 审计查询与完整性 | 可按运行/节点/操作人/时间查询导出；篡改可检出 | GOV-06、NFR-11 |
| AC-08 | 预算耗尽 | 停止产生新调用，等待人工决定 | GOV-01 |
| AC-09 | 启用合规规则包（等保 2.0 最新、数据分类分级最新） | 自动加载对应检查并触发合规人工门禁，不可绕过 | GATE-08、NFR-09 |
| AC-10 | 多仓需求 | 各仓 PR/MR 生成并关联同一需求；聚合状态正确 | REQ-03、DEL-02 |
| AC-11 | 交付摘要生成 | 门禁结论与运行结果一致；改写不翻转通过/未通过 | MODE-03、DEL-03 |
| AC-12 | 抽查发现门禁逃逸 | 触发规则修复、回溯扫描与恢复评审；暂停扩大 GDM 范围 | MODE-06、MET-02 |
| AC-13 | 人工签字二次认证与移动端审批 | 无/过期 step-up token 被拒；移动端与桌面等效；同名审批只生效一次 | HUM-03、HUM-04、NFR-13 |
| AC-14 | 条件路由与汇合 | 未选中分支 skipped；`all_success` 与 `none_failed_min_one_success` 行为正确；stale 产物不进入下游 | SOP-03、SOP-04、SOP-08 |
| AC-15 | 打回与重试 | 非法 `rejectTo` 保存被拒；打回仅作用于上游祖先；超过 `maxReworks` 转人工/失败 | SOP-05、SOP-06 |
| AC-16 | 运行崩溃恢复 | 重启后不重跑已成功节点、不重复创建 MR/回写；检查点哈希校验 | WS-04、GOV-05、NFR-04 |
| AC-17 | TAPD/Jira 双向同步与幂等 | 重复导入不重复建单；回写含摘要/PR 链接/状态；失败可重试且审计 | SYNC-01/02/03 |
| AC-18 | 提示注入与不可信附件 | 恶意指令不改变门禁/工具权限；可疑内容被标记并审计 | NFR-10、TOOL-02 |
| AC-19 | 接管互斥与并发审批 | 同一工作区仅一个编辑者；同一节点并发审批只生效一次 | WS-05、GOV-04 |
| AC-20 | 模型/执行器切换 | 换模型/CLI 后门禁与审计输出一致，模型用量与成本记录正确 | EXE-01/02、MET-01 |

---

## 8. 度量口径（摘要）

| 指标 | 操作定义 | 数据来源 | 方向/类型 |
|---|---|---|---|
| 人工门禁一次通过率 | 首次提交即通过的人工门禁数 / 全部已决策人工门禁数（周/月） | HumanDecision / 审批事件 | 上升 / 成效 |
| 人工干预密度 | (打回 + 接管 + 终止次数) / 节点执行总次数 | 运行事件 | 下降但不趋零 / 护栏 |
| 同类需求返工率 | 同一 SOP/模板下发生 ≥1 次门禁失败后重试的需求数 / 该模板下已完成需求数；另记“重试次数中位数” | 运行事件 | 下降 / 成效 |
| 门禁平均等待时长 | 人工门禁从进入等待到完成决策的平均时长（与执行时长分列） | 审批事件 | 下降 / 护栏 |
| 端到端交付周期 | 需求提交到可评审 PR/工单产出的墙钟时间中位数（不含人工等待） | 运行事件 | 缩短 / 成效 |
| 单位交付成本 | 每完成需求的运行时成本（USD）+ 人工门禁工时折算（口径参照 LoopForge 配置） | 用量/定价/工时登记 | 可归因 / 成效 |
| 合规规则集门禁逃逸数 | 后验审查确认“启用的合规规则集应拦截而未拦截”的问题数 | 合规复核登记 | 趋零 / 否决（合规） |
| 交付模式门禁逃逸数 | 后验审查确认的“启用的质量/合规规则集应拦截而未拦截”问题数，由合规/质量负责人复核 | 审计抽样/事故复盘/合规检查 | 趋零 / **否决性** |
| 交付模式活跃使用者数 | 每月提交至少一个需求/缺陷的非研发人员数 | 需求与用户事件 | 上升 / 采用广度 |
| 交付模式需求占比 | GDM 发起运行数 / 全部需求运行数 | 运行事件 | 上升并稳定 / 采用广度 |
| 升级率与升级后一次通过率 | 升级到 OGM 的需求数 / GDM 需求数；升级后首次门禁通过比例 | 运行与升级事件 | 健康可控 / 护栏 |
| 业务人员首次成功交付时间 | 新业务用户从首次登录到完成一个需求并通过全部门禁的中位时间 | 用户与运行事件 | 下降 / 成效 |
| 越权尝试拦截数 | 服务端拒绝的越权配置/绕过门禁请求数（均伴审计） | 审计事件 | 有拦截且留痕 / 安全护栏 |
| 成本未知占比 | costStatus=unknown 的调用/运行数占比 | 用量记录 | 下降 / 数据质量 |

否决性流程：任一来源发现逃逸 → 合规/质量负责人复核登记 → 暂停该项目扩大 GDM 开放范围 → 根因分析并修复规则集 → 同规则集历史运行回溯扫描 → 复盘通过后恢复并更新规则版本。

---

## 9. 实施路线

| 阶段 | 范围 | 主要需求 | 退出标准 |
|---|---|---|---|
| 阶段一：AI 编排主链与双模式闭环 | 单租户平台部署；需求手工/TAPD/Jira 导入；澄清；角色（3 个核心角色 + 需求分析/评审）；LOOP 串行 + 条件分支 + 基础并行；四类节点（agent/script/approval/sop 最小）；VerificationGate（command/manual）；GateResult；运行工作区 + Docker 沙箱 + Runner；MR 创建（GitHub/GitLab）；人工审批 + 二次认证 + 移动端审批；GDM 摘要/OGM 基础控制面；事件/遥测/审计；预算上限；成本记录；TAPD/Jira 基础导入与回写 | MODE-01~05、REQ-01~08、ROLE-01~06、SOP-01~06、SOP-08~10、GATE-01~07、HUM-01~07、WS-01~03、WS-07、EXE-01~02、TOOL-01~02、DEL-01~03、SYNC-01~03（基础）、GOV-01~06、CFG-01、MET-01~02 | 真实需求/缺陷从业务输入到可评审 PR 全链跑通；AC-01~03、05~08、11、13、15、17~20 通过；预算耗尽停止；审计可追溯 |
| 阶段二：多仓并行、子 SOP、接管与知识库 | 多仓并行与汇合规则完整化；子 SOP 复用与嵌套；中途接管 + 工作区编辑/检查点恢复；预览服务；通知渠道完善；知识库连接器（2-3 类 + MCP 兜底） | SOP-04（完整）、SOP-07~08、WS-04~06、KB-01、HUM-07、DEL-02 | AC-04、10、14、16 通过；多仓/并行/接管/恢复实测；知识引用可回溯 |
| 阶段三：规则包、合规、度量与复盘 | 合规规则包（等保 2.0 最新、数据分类分级最新）、零售业务分支覆盖、隔离检查；Run Eval；复盘；SOP 模板库；成本与度量报表完善；TAPD/Jira 深度字段映射 | GATE-08、MET-01~03、EVO-01、NFR-09/11 | AC-09、12 通过；规则包启用不可绕过；复盘可驱动规则/模板修订 |
| 阶段四：受控自进化与开源准备 | RSI（提案/回放/灰度/回滚、默认关闭）；会话工作区/定时派发等按需启用；配置导出/导入；部署文档与开源包（MIT） | EVO-02、NFR-06/14 | AC-12 持续生效；开源包可独立部署；RSI 提案需人工确认可回滚 |

---

## 10. 依赖、假设、风险与待确认

**依赖**
- LoopForge 代码基线（commit `d648d89a`）与其依赖：Go 1.26.11、MySQL（gorm）、gin、嵌入式前端（`web/`、`chatbot/`）、执行器 CLI（Codex/Claude Code/CodeBuddy 等）。
- 公司身份体系（SSO/OTP 能力）用于二次认证；Git 托管（GitHub/GitLab）凭据；TAPD/Jira API 或 MCP 适配。

**假设**
- 公司内部可提供稳定内网/外网访问与一台（或多台）可运行 Docker/Go 服务的执行机器；允许安装 agent CLI。
- 人工签字者为可审计的真实身份；模型供应商与模型由使用者自行选择并自备凭据（或平台共享 Key）。
- 一期以运行工作区为主，会话工作区与定时派发作为后续可选项。

**风险与对策**
| 风险 | 影响 | 对策 |
|---|---|---|
| GDM 被误当“降级模式”绕过治理 | 门禁逃逸、否决指标受损 | 服务端强制、无跳过入口、逃逸限流/回溯、审计抽检、二次认证 |
| 模型/执行器波动导致门禁误判 | 误打回、用户不信任 | 确定性脚本门禁优先；门禁独立于供应商；独立评审与证据引用 |
| 人工门禁成为瓶颈 | 交付周期长、业务流失 | 迁移到移动端审批；催办/升级；单次通过率与等待时长度量优化 |
| 提示注入/仓库与附件内容不可信 | 越权写操作、数据泄露 | 数据/指令分离；沙箱隔离+默认拒绝出网；写工具审批；注入检测 |
| Promp/配置变更破坏在途运行 | 运行不可重复、审计缺口 | 运行快照 + 版本固定；DefinitionRevision；迁移显式化 |
| TAPD/Jira 字段与状态差异 | 同步冲突、丢单 | 可配置字段/状态映射；外部内容哈希；幂等键；对账与重试 |
| 成本/度量口径不一致 | 归因失真、误判 | 参照 LoopForge 口径；costStatus 三态；定价版本；口径文档化 |
| 开源后部署形态多样 | 支持成本与安全风险 | 仅发布受支持的自托管方案；文档化边界（单租户）；明确非多租户隔离 |

**待确认（实现前）**
1. 等保定级（二级/三级）与规则包控制项清单：按部署环境在阶段三前确认。
2. Jira 适配方式：REST API 直连 vs 经 MCP（或两者都支持）；字段映射模板先以默认映射落地后按项目校准。
3. TAPD 回写范围（状态流转、评论、附件）与写权限；沿用 LoopForge TAPD 适配器细节核对。
4. LoopForge 成本归因/工时折算的具体参数（与 LoopForge 现有配置对齐后固化为平台配置）。
5. 开源许可与范围确认（当前假设 MIT，参考 LoopForge）。

---

## 附录 A：与 v1.3 FR 编号对照

| v1.3 FR | 本版对应 | 说明 |
|---|---|---|
| FR-01 多仓项目绑定 | REQ-03、DEL-02 | 细化仓库选择、分支与多仓 MR |
| FR-02 仓库访问与分支策略 | DEL-01、WS-07 | Git 托管/凭据注入 |
| FR-03 交付参数档案 | CFG-01、SOP-09 | 按 LoopForge 能力重构为项目级档案 + 快照 |
| FR-04 角色定义与版本化 | ROLE-01、ROLE-02 | 对齐 AgentDefinition 与 DefinitionRevision |
| FR-05 预置角色模板 | ROLE-03 | 保留 9 个角色 |
| FR-06 能力声明与执行器绑定 | ROLE-04、EXE-01/02 | 模型运行时自选 |
| FR-07 SOP 可视化编排 | SOP-01、SOP-02 | — |
| FR-08 节点执行语义 | SOP-02 | 四类节点 + 兼容 command |
| FR-09 门禁不可绕过 | GATE-01~05 | 对齐 VerificationGate/GateResult |
| FR-10 条件分支与并行 | SOP-03~05 | 对齐条件路由/joinRule/rejectTo |
| FR-11 中途接管与干预 | WS-05 | 租约 + 再验证 |
| FR-12 流水线视图 | MODE-03、GOV-03、SOP-10 | 事件/遥测/运行视图 |
| FR-13 人工门禁工作台 | HUM-01、HUM-02、HUM-07 | 审批人解析与待办通知 |
| FR-14 补充标准接口 | REQ-05、HUM-02 | 澄清与人工反馈 |
| FR-15 多租户隔离检查 | GATE-08 | 改为可启用规则集 |
| FR-16 合规规则集 | GATE-08、NFR-09、NFR-11 | 等保 2.0 最新 + 数据分类最新 |
| FR-17 零售业务分支覆盖 | GATE-08 | 规则集 |
| FR-18 数据影响范围声明 | GATE-08、REQ-05 | 高敏感强制合规路径 |
| FR-19 预算与迭代治理 | GOV-01、MET-01 | 等待不计墙钟 |
| FR-20 工具权限与风险控制 | TOOL-01、TOOL-02、HUM-03 | MCP + 审批 + 二次认证 |
| FR-21 重试、熔断与无进展检测 | GOV-02、SOP-06 | 错误分类 |
| FR-22 状态持久化与恢复 | GOV-03~05、WS-04 | 租约/检查点/幂等 |
| FR-23 审计与可解释性 | GOV-06、GOV-03 | 审计事件与遥测 |
| FR-24 运行后复盘 | EVO-01、MET-03 | 含 Run Eval |
| FR-25 SOP 模板库 | EVO-01、SOP-01 | 版本与模板 |
| FR-26 反馈闭环注入 | SOP-06、REQ-05 | carryOver/feedback |
| FR-27 双模式定义与权限绑定 | MODE-01~02 | 能力授权 |
| FR-28 业务输入与引导问答 | REQ-01、REQ-05 | 澄清结构化 |
| FR-29 交付接口与摘要 | DEL-03、MODE-03 | 摘要生成约束 |
| FR-30 隐式治理契约 | MODE-01、MODE-03、GATE-05 | — |
| FR-31 升级到编排模式 | MODE-05 | 连续性 |
| FR-32 升级信号与风险提示 | MODE-05、HUM-05 | — |
| FR-33 不可绕过与审计可查 | GATE-05、MODE-03/04、GOV-06 | — |
| FR-34 权限矩阵与项目级授权 | MODE-02 | — |
| FR-35 采用度量与逃逸否决 | MET-02、MODE-06 | — |
| FR-36 运行配置快照 | SOP-09 | — |
| FR-37 人工门禁认证与移动端 | HUM-01~04、NFR-13 | 二次认证 + 移动端 |
| FR-38 接管互斥与再验证 | WS-05 | — |
| FR-39 并行汇合与冲突 | SOP-04 | joinRule |
| FR-40 TAPD/Jira 同步 | SYNC-01~03 | 细化字段映射 |
| FR-41 通知与待办 | HUM-07、HUM-04 | IM/移动端 |
| FR-42 提示注入防护 | NFR-10、TOOL-02 | 数据/指令分离 |

## 附录 B：LoopForge 代码依据索引

| 主题 | 参考位置 |
|---|---|
| 产品与概念说明 | `README.zh-CN.md`、`docs/architecture.md`、`docs/sop-conditional-routing.md` |
| LOOP/Workflow 定义与校验 | `internal/domain/workflow.go`、`internal/domain/workflow_graph.go`、`internal/domain/workflow_reject.go`、`internal/engine/workflow_graph.go`、`internal/engine/workflow_routing.go` |
| 角色（Agent）定义 | `internal/domain/agent.go` |
| 门禁/校验 | `internal/domain/verification.go`、`internal/engine/gate_submit.go`、`internal/gatemcp/server.go` |
| 运行/节点/产物/门禁结果 | `internal/domain/run.go`、`internal/engine/run_state.go`、`internal/engine/run_start.go`、`internal/engine/node_outcome.go` |
| 审批人/审批 | `internal/domain/approvers.go`、`internal/httpapi/runs.go` |
| 需求/Playbook/澄清 | `internal/domain/issue.go`、`internal/domain/issue_sop.go` |
| 项目/成员/角色 | `internal/domain/project.go`、`internal/httpapi/project_write_access.go` |
| 沙箱档案/驱动 | `internal/domain/assets.go`、`docs/deployment.md`、`docs/conversation-workspaces.md` |
| 工作区/接管/检查点 | `internal/engine/workspace_*.go`、`internal/runtime/`、`migrations/013_workspace_checkpoints.sql` |
| 执行器与模型 | `internal/runtime/agent_cli*.go`、`internal/domain/catalog.go`（执行器定义）、`docs/deployment.md` |
| MCP / 平台 MCP / Gate MCP | `internal/mcpclient/`、`internal/mcpserver/`、`internal/gatemcp/server.go`、`cmd/agentflow-mcp`、`cmd/agentflow-gate-mcp` |
| 知识库连接器 | `internal/knowledge/`、`docs/KNOWLEDGE_SPEC.md` |
| 跟踪器/同步 | `internal/tracker/`、`internal/domain/sync.go`、`migrations/` 相关表 |
| 通知/IM/审批卡片 | `internal/notification/`、`docs/im-channels.md` |
| 运行评估/指标/成本 | `internal/domain/run_eval.go`、`internal/domain/run.go`（TokenUsage）、`internal/repo/analytics*.go` |
| 自进化 RSI | `internal/evolution/`、`internal/domain/evolution.go`、`docs/rsi-workbench.md` |
| 凭据加密/API Token | `internal/credcrypt/`、`internal/repo/`（api token / credentials） |
| 部署与升级 | `docs/deployment.md`、`compose.yaml`、`migrations/`、`Dockerfile` |
