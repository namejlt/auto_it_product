# RetailLoop 产品需求说明书（细化版 v1.6）

| 项 | 内容 |
|---|---|
| 产品名称 | RetailLoop（公司内部 IT 研发交付生产线） |
| 文档版本 | v1.6（在 v1.5 基础上明确 LoopForge 参考底座与 opcflow 契约失效语义借鉴、300 人团队复用/自研边界、交付形态参数化、隐式治理解释器与零售门禁规则集细化，可替换 v1.5） |
| 主要参考 | LoopForge 源码 `/Users/tynam/work/code/github.com/tencent/loopforge`，commit `d648d89a`（2026-12，Go 1.26.11 模块 `agentflow`）；opcflow 的契约失效与传播语义（仅作门禁语义设计参考，不引入其运行时作为第二编排引擎） |
| 适用对象 | 产品、交付、研发、架构、测试、安全合规、流程/标准维护者、发布负责人、业务验收人 |
| 文档状态 | 需求基线，供技术设计（见 `docs/design/RetailLoop-TDD-v1.2.md`）与实现验收使用 |

> 阅读说明：本版在 v1.5 基础上，落实“300 人团队自建 AI Coding 平台”的边界判断：RetailLoop 是通用 AI Coding 工具（Claude Code / Codex / Cursor 等）的编排、治理与业务交付层，而非替代品；以 LoopForge 作为编排与治理层的参考底座二次开发，吸收 opcflow 的契约失效与传播机制强化门禁语义，坚决复用执行器、沙箱、模型适配与 Git 集成；自研投入集中在零售行业知识、门禁规则集、业务侧交互（GDM + 隐式治理解释器）与交付形态参数化。文中“LoopForge 依据”给出可直接查证的代码/文档位置；“需求编号”采用域前缀（MODE/REQ/PL/INTAKE/ROLE/SOP/GATE/HUM/UX/WS/EXE/TOOL/KB/DEL/SYNC/ENV/DEP/GOV/OPS/CFG/CON/MET/EVO/NFR），与 v1.3 FR 编号的对照见附录 A，新增条目索引见附录 C。

## 变更记录

| 版本 | 变更摘要 |
|---|---|
| v1.0 | 初版：多智能体编排、角色/SOP/门禁、零售特化、SaaS/私有化参数化 |
| v1.1 | 引入双使用模式（引导式交付 / 编排治理）；明确权限收窄、界面简化、治理审计后台强制；新增交付接口与审计 |
| v1.2 | 明确术语边界；补领域模型、运行治理策略、接管与再验证、并行汇合、安全与提示注入、进度与验收口径 |
| v1.3 | 落地首批决策：内部 IT 服务生产线、单租户、内网/外网自托管、开源可部署、取消 SaaS/私有化双形态；一期聚焦 AI 编排需求到交付全环节；TAPD/Jira；等保 2.0 最新与最新数据分类分级；模型自选；成本参照 LoopForge；人工签字二次认证 + 移动端审批 |
| v1.4 | 基于 LoopForge 源码细化：节点/边/条件路由/汇合规则/打回与重试/产物契约/门禁结果/工作区/沙箱/执行机器/知识库/MCP/通知/自进化等全部落到具体机制与字段；需求条目域化编号；新增 CFG、WS、EXE、TOOL、KB、SYNC、GOV、MET、EVO 细化条目；更新验收标准与路线图；附录给出 LoopForge 代码依据与 v1.3 对照 |
| v1.5 | 落实契合度检查结论与确认口径：明确平台核心是 AI 编排（需求→实现代码→完成业务），集成/部署/测试等环节按公司现有工具链通过连接器触发对接，平台不实现 CI/CD/部署/测试引擎；交付终点延伸到集成分支合并、测试环境部署、健康检查、集成/E2E 测试与测试报告（外部系统执行、平台校验证据）；新增产品线/版本层级（PL）、外部环境引用与交付连接器（ENV/DEP）、GDM 服务目录/自动分诊/通道健康（INTAKE）、GDM 工作台体验（UX-01）、业务验收包（DEL-04）与验收工作台（HUM-08）、需求基线变更（REQ-09）、治理资产变更流程（GOV-07）、产线运营台（OPS-01）；统一阶段范围并新增 AC-21~AC-28 |
| v1.6 | 明确企业自建 AI Coding 平台与通用编码工具的正交互补定位，以及 300 人团队“坚决复用 / 薄封装 / 值得自研”三层边界（复用 LoopForge 执行器/沙箱/Runner/模型适配/Git 集成，不自研执行器与沙箱轮子）；借鉴 opcflow 契约失效与传播机制，新增契约图、证据/审批失效、门禁 `stale` 判定与重验传播（CON-01~05）；新增交付形态档案（DeliveryProfile：交付形态作为 SOP 一等参数驱动规则集/脚本检查/合规角色）与新版 CFG；新增 GDM 隐式治理解释器（GATE-10/UX-02）；细化零售行业规则集（价格来源、优惠叠加、库存锁定、支付回调幂等、售后退款、履约分配、结算入账）与多租户隔离/等保/数据不出域检查；新增薄模型治理网关（EXE-03）、专有维护者角色与知识维护（ROLE-07/ROLE-08）、AC-29~AC-34 |

---

## 1. 产品定位与范围

### 1.1 定位

RetailLoop 是公司内部的 **IT 研发交付生产线**：把产品/交付提出的需求或缺陷，按产品线与版本组织，经 AI 多智能体 LOOP（由 Agent 节点、Script 节点、人工审批节点、子 SOP 与确定性交付动作节点组成）从需求分析、设计、开发、测试、独立评审，推进到集成分支合并、测试环境部署、集成/E2E 测试、业务验收与版本交付。

**集成与部署等执行环节优先对接外部系统**（Git 托管、CI/CD、环境/部署平台、测试平台、发布系统等）：RetailLoop 负责 AI 编排、触发、状态回传、门禁与证据校验，不重复建设 CI/CD、部署编排或测试执行引擎。

**完整交付物**至少包含：可评审 PR/MR、**测试环境成功部署记录与访问信息**、**测试环境集成/端到端测试报告**、业务验收包与验收结论、工单回写与交付摘要。只生成 PR 而未打通测试环境验证的，不视为完整交付。

系统部署在公司内网或外网均可，内部为**单租户**；如开源发布，任何组织可自行部署。平台自身不存在 SaaS 与私有化两套交付形态。

**基本范式**：人设定标准 → Agent 执行标准 → 运行时与门禁强制标准 → 人做关键判断。

**职责边界（一期落地口径）**：

| 环节 | RetailLoop 承担（AI 编排核心） | 外部系统/连接器承担 |
|---|---|---|
| 需求 → 规格 | 澄清、验收标准、分诊、版本归属、基线变更控制 | TAPD/Jira 导入与回写；知识库只读检索（按需） |
| 规格 → 代码 | Agent 编排、上下文与工作区、沙箱执行、脚本/独立评审门禁、检查点与审计 | Git 托管分支/PR/MR；模型服务与执行器 CLI |
| 代码 → 合入集成 | PR 门禁校验、版本/分支映射、幂等触发与证据校验 | 外部 CI/CD/代码托管执行集成分支合并并返回提交/状态 |
| 合入 → 测试环境可测 | `delivery` 节点编排、环境引用、触发部署、回收部署与健康证据 | 部署平台/容器平台执行部署并提供测试环境 URL/健康结果 |
| 可测 → 有效测试 | 触发必测套件、校验 TestReport 与提交/环境匹配、失败打回/重试/回滚触发 | CI 或测试平台执行集成/E2E 测试并产出报告与证据 |
| 可测 → 业务完成 | 验收包、业务验收工作台、移动端二次认证验收、版本视图、工单回写与审计 | 外部测试环境入口、IM 通知；发布系统（二期）执行预发/生产发布 |
| 运维与治理 | 通道健康、OPS 待办、治理资产变更（校验/仿真/复核/发布/回滚）、度量 | 外部监控/运维/发布系统按需接入；专有维护者处理外部系统异常 |

原则：平台不重复实现公司已有的 CI/CD、部署、环境或测试执行平台；未接入外部系统的环节不得伪装为已完成，应阻断并明确提示。平台只负责连接器触发、状态回传、证据校验、门禁与审计。

**与通用 AI Coding 工具的关系（正交互补，不是替代）**

- Claude Code、Codex、Cursor 等通用 AI Coding 工具提供编码与交互能力，RetailLoop 不复制它们，也不重建 IDE/CLI；RetailLoop 是叠在其上的**企业级编排与治理层**，复用其模型与编码能力，补齐公司私有上下文知识、零售/合规门禁、可审计交付流程与业务验收闭环。
- 开发者可继续使用熟悉的编码 CLI/IDE：RetailLoop 在受控沙箱内运行绑定的执行器 CLI，也通过 GitHub/GitLab PR/MR 接入人工或外部工具产出的变更；不要求开发者放弃已有工具。
- 平台的差异化价值来自“**私有上下文知识 + 隐式治理 + 业务验收 + 交付证据**”，而非重新实现模型层或 Agent 引擎层。

**参考底座与二次开发原则**

- **LoopForge 作为编排与治理层的参考底座**（源码级 fork + 可同步上游）：直接复用其执行器 CLI 适配、Docker/Native 沙箱、Runner、工作区/检查点、Workflow 引擎、Gate/MCP、知识库、通知、成本与评估能力。RetailLoop 新增的是治理层，不改写引擎核心语义。
- **opcflow 仅借鉴契约失效与传播机制**：吸收其“契约版本变化沿依赖图传播失效”的语义，用于强化门禁（契约图、证据/审批失效、门禁 `stale` 判定与最小范围重验），不引入 opcflow 运行时作为第二编排引擎。
- **模型层与 Agent 引擎层采购或复用开源**：私有化模型与前沿模型通常存在 3–12 个月能力差距，自研模型/Agent 引擎追赶不经济；平台只做一层薄的模型治理网关（路由、配额、审计、脱敏、成本、熔断）。

### 1.2 复用/自研边界（300 人团队口径）

| 层级 | 决策 | 具体范围 | 边界约束 / 说明 |
|---|---|---|---|
| 执行器与沙箱 | **坚决复用** | LoopForge 已适配的编码 CLI（Codex、Claude Code、CodeBuddy 等）、Docker/Native 沙箱、Runner、工作区与检查点 | 不自研执行器适配层、沙箱/容器运行时或调度轮子；RetailLoop 只做预检、角色绑定与故障转译 |
| 模型调用与路由 | **复用 + 薄网关** | LoopForge 模型适配器 + RetailLoop 薄模型治理网关（多供应商路由、配额、审计、脱敏、成本、熔断） | 不自研基础模型或训练平台；不绑定单一供应商；按任务类型、数据敏感级、成本与可用性路由；私有化模型与商用模型并存 |
| 代码托管集成 | **直接集成** | GitHub / GitLab 分支、PR/MR 创建、评审状态查询、受控合并触发 | 不自建 Git 托管层；不在平台内保存仓库副本作为事实源；合并由外部系统执行、平台触发与校验证据 |
| 编排与治理引擎 | **复用 LoopForge** | Workflow 定义、条件路由、并行汇合、打回重试、GateResult、MCP、审批、审计、知识库、通知 | 不改写引擎核心状态机；通过扩展点与新增包实现治理层能力，保持上游可合并性 |
| 契约失效与传播 | **借鉴 opcflow + 薄自研** | 契约版本/摘要、依赖图、失效传播、证据与审批失效、门禁 `stale`、最小范围重验 | 只做门禁语义增强层，不引入第二编排引擎；复用 LoopForge 事件/检查点/快照与引擎重算就绪节点 |
| 零售行业知识层 | **值得自研（护城河）** | 私有组件库、业务术语、零售领域规则、历史交付案例、产品线上下文、测试数据约束 | 由知识维护者持续运营；经 LoopForge 知识库连接器/只读 MCP 注入；开源仅提供框架与脱敏示例 |
| 零售与合规门禁规则集 | **值得自研（护城河）** | 多租户隔离检查；零售业务分支覆盖（价格来源、优惠叠加、库存锁定、支付回调幂等、履约分配、售后退款、结算入账）；私有化等保 2.0 最新、数据分类分级与数据不出域检查 | 声明式规则包 + 脚本/独立评审检查，瓶颈不在通用编排；专职维护者按受控变更发布；规则包不得被交付形态参数关闭强制项 |
| 业务侧交互与隐式治理解释器 | **值得自研（护城河）** | GDM 服务目录、澄清、验收包、移动审批；把门禁失败翻译为业务语言并给出可选决策 | 业务人员不接触节点日志/堆栈；解释器只解释、不改写门禁事实，不得翻转通过/未通过结论 |
| 交付形态参数化 | **值得自研（薄配置层）** | 交付形态档案（DeliveryProfile）作为 SOP 一等参数，注入并驱动规则集激活、脚本验证项、合规角色、环境与连接器绑定、验收证据要求 | 不是新执行引擎；不重复实现 LoopForge 条件路由，而是在运行启动前把形态参数物化为可审计的规则/角色/证据清单并写入快照 |
| 外部交付连接器 | **薄适配** | CI/CD、部署、测试、发布系统的连接器（触发/查询/回调/证据校验） | 不重造外部系统能力；每个外部系统只写适配器；未接入时阻断并提示维护者 |
| 交付/业务体验 | **自研** | 产品/交付验收工作台、移动端审批、版本交付视图、产线运营台 | 与 OGM 共享同一运行时、门禁与审计，不形成第二套状态机 |

**投入原则**：

- **三问准入**：任何自研需求须同时满足“开源/采购无法满足 + 涉及公司专有知识或规则 + 显著提升门禁有效性或业务交付体验”，否则默认复用或采购。
- **团队建议**：按编排治理扩展（复用 LoopForge 扩展点）、零售规则与知识运营、GDM/隐式治理解释前端、平台运维与连接器四个方向配置；不设模型训练、执行器适配、沙箱、CI/CD 或 Git 平台自研团队（可按实际资源合并小队，但上述边界不突破）。
- **开源策略**：RetailLoop 可开源框架、通用规则模板与 Mock 连接器；公司私有组件库、业务术语、零售规则包和历史案例作为私有资产不随开源发布。开源部署形态与内部单租户形态一致。

### 1.3 一期范围（AI 研发交付闭环）

一期以打通 **需求到测试环境可测与业务验收** 的完整闭环为核心，覆盖：

1. **产品线与版本**：产品线 → 项目/仓库 → 版本（发布/迭代）→ 需求/缺陷；提供版本交付视图与聚合状态（PL）。
2. **零配置入口与分诊**：产品/交付在服务目录按产品线提交需求或缺陷；系统自动分诊并匹配项目/仓库/Playbook/规则集；技术通道问题转维护者待办（INTAKE）。
3. **需求/缺陷接入与变更**：平台手工创建或从 TAPD/Jira 导入；保留来源与外部引用；运行中需求/验收标准变更受控（REQ）。
4. **澄清与分析**：结构化澄清问答（问题/选项/自由文本/附件），生成可执行规格、验收标准与数据影响声明。
5. **LOOP 编排与运行**：按 Playbook 绑定 LOOP → 预检 → 运行（Agent/Script/Approval/子 SOP/集成与部署动作，串行/并行/条件路由/打回/重试）。
6. **门禁与独立评审**：脚本检查、独立评审 Agent、人工审批、MR 门禁、规则包检查；结果结构化、不可绕过。
7. **工作区与执行**：隔离运行工作区、Docker/Native 沙箱、执行机器 Runner；基础接管与检查点恢复。
8. **集成、测试环境部署与完整测试（触发外部系统）**：PR/MR 门禁通过后，由平台交付连接器触发外部系统完成受控集成分支合并 → 测试环境部署 → 健康检查 → 集成/端到端测试，并回收部署记录、测试环境 URL 与测试报告作为证据；部署失败/测试失败打回或重试，支持触发外部回滚（DEP/ENV）。平台不实现部署与测试执行本身。
9. **业务验收与交付接口**：业务验收包（验收标准逐条对照、测试证据、预览/截图、风险与回滚/交接说明）、产品/交付验收工作台、移动端二次认证验收、回写 TAPD/Jira、交付摘要（DEL/HUM）。
10. **治理与产线运营**：专有人员维护角色、SOP、门禁、规则包、环境与交付档案；配置变更支持校验、仿真/报告模式、复核、发布、灰度与回滚；产线运营台处理通道异常、审批积压与部署失败；预算/重试/熔断、审计追溯、成本与度量（GOV/OPS/MET）。
11. **双使用模式**：引导式交付模式（GDM）与编排治理模式（OGM）共享同一运行时与审计；GDM 面向产品/交付/业务验收，OGM 面向研发与专有维护人员。
12. **契约失效与传播（门禁语义增强）**：需求/规格/代码/测试/证据/规则包/交付形态变更时，按契约依赖图传播失效；受影响门禁、证据与人工审批标记为 `stale`，阻止其继续作为下游依据，并触发最小范围重验（CON）。
13. **交付形态参数化、隐式治理解释与薄模型网关**：交付形态档案作为 SOP 一等参数注入，驱动规则集、脚本检查、合规角色与环境/连接器选择（CFG）；门禁失败译为业务语言并提供可选决策（GATE-10/UX-02）；模型调用经薄网关统一路由、配额、审计与脱敏（EXE-03）；首批零售核心规则集纳入一期验收（GATE-08）。

### 1.4 二期及以后（按需）

- **多环境发布**：通过外部系统触发预发/生产发布，平台提供生产发布审批与二次认证、灰度/开关信息登记、发布说明（Release Note）、上线验证与生产回滚触发（在一期测试环境打通的基础上扩展）。
- 多仓并行完整化、更深层子 SOP 复用、Playbook 组合、接管与再验证完整版、预览服务完善、知识库连接器、运行评估（Run Eval）、复盘与 SOP 模板库、跨产品线组合视图。
- 合规与零售规则集扩展（等保 2.0 最新全量控制项、最新数据分类分级、零售全业务分支覆盖与规则仿真优化；核心规则骨架与首批零售分支一期落地）。
- 受控自进化（RSI）：提案、回放、灰度、回滚（默认关闭，人工确认）。
- 会话工作区、定时派发等 LoopForge 已有能力的按需启用。

### 1.5 明确不做

- 不做全自动无人值守交付；人工门禁是一等公民。
- 不做 Agent 自审批、生成者自签字；执行角色不能给自己的产物签核。
- 不做“无门禁的简单模式”；GDM 的简单体现在交互与控制面隐藏，不体现在运行时检查缺失。
- 不做 GDM 修改角色/LOOP/门禁/交付参数；不做已升级运行的降级（避免治理痕迹消失）。
- 不做以 GDM 为名的无审计旁路；不做 Agent 未经门禁与审批自动合并到主分支或自动生产发布。集成分支合并与测试环境部署由平台按门禁与项目策略触发外部系统执行；主分支合并与预发/生产发布必须人工门禁与二次认证。
- 一期不把“只生成 PR”当作完整交付：必须至少打通集成分支合并、测试环境部署与测试环境验证；测试环境不可用时明确阻断并告警，不以跳过部署代替。
- 不做 CI/CD、部署编排、Kubernetes/环境管理、测试执行平台本身；这些通过连接器对接外部系统，RetailLoop 只提供触发、回调/轮询、门禁判定与证据留存。
- 不做供应商锁定的编排语义；模型运行时自选。
- 不做单巨型 Agent 包办所有环节。
- 一期不做 SaaS 多租户与离线许可机制；一期不做 RSI 自动改写 SOP，自进化先做复盘辅助人决策；一期不强制生产环境部署（但预留环境/部署模型与生产发布门禁）。
- 不做通用 AI Coding IDE/CLI，不替代 Claude Code、Codex、Cursor 等通用工具；不自研基础模型、模型训练平台，不追逐前沿模型差距。
- 不自研执行器适配层、沙箱/容器运行时或 Runner 轮子；直接复用 LoopForge 已适配能力。
- 不自建 Git 托管层，不重造 CI/CD、部署编排、测试执行或环境管理平台。
- 不引入第二套工作流/编排引擎；opcflow 仅借鉴契约失效与传播语义，落地为 LoopForge 上的门禁增强模块。
- 不以交付形态参数化削减强制合规门禁：交付形态只能激活或追加适用的规则集、脚本检查、合规角色与证据要求，不能关闭法定、等保或平台强制门禁。

---

## 2. 使用模式与权限模型

### 2.1 术语与正交关系

| 概念 | 取值 | 说明 |
|---|---|---|
| 使用模式 | GDM（引导式交付模式）、OGM（编排治理模式） | 描述“谁在用、能看到/操作什么”，是用户在项目中的权限视图；同底座同运行时 |
| 交付参数档案 CFG 与交付形态档案 | `internal-it-service` 为内置默认；交付形态档案（DeliveryProfile）按产品线/版本/项目绑定 | 描述“按什么标准交付、以何种形态交付”：交付形态作为 SOP 一等参数，驱动规则集激活、脚本验证项、合规角色、环境与连接器及证据要求 |
| 契约 CON | 需求/规格/产物/测试/证据/审批/规则包/交付形态的版本化契约与依赖图 | 描述“什么变了、哪些结论失效、需要重验到哪一步”；门禁与验收必须校验输入契约摘要，失效即 `stale` |
| 产品线 PL 与版本 VER | 产品线 → 项目/仓库 → 版本（发布/迭代）→ 需求/缺陷 | 描述“为哪条产品线、哪个版本交付”；版本是交付聚合、部署与验收的主对象 |
| 环境 ENV 与交付对接 DEP | 外部环境引用 + 交付连接器（一期至少测试环境/测试平台） | 描述“触发哪个外部系统、如何验证、如何回滚”；外部系统执行集成/部署/测试，平台负责触发、状态与证据；记录可审计 |
| 部署形态 | 单租户自托管（内网/外网） | 平台自身不区分 SaaS/私有化；开源可部署 |

### 2.2 需求条目

**MODE-01 双模式同底座（GDM / OGM）**
- GDM 面向产品、交付、业务验收人：在服务目录中以业务语言提交需求/缺陷、回答澄清、补充规则与验收标准、选择/确认产品线与版本（或由系统推荐）、完成业务验收、查看验收包与交付摘要；不需要选择项目/仓库/Playbook/环境。
- OGM 面向研发负责人、架构师、QA、合规与流程/标准维护者、发布负责人：产品线与版本管理、角色管理、LOOP/Playbook 编排、门禁与规则集配置、交付连接器与环境引用、沙箱/执行机器、模型策略、接管、治理资产变更发布、审计下钻、成本与度量、产线运营。
- 二者共享同一运行时、同一角色定义、同一门禁规则、同一审计存储、同一配置快照机制；GDM 不减少任何门禁、独立评审、签字与审计。
- LoopForge 依据：`internal/domain/agent.go`（角色）、`internal/domain/workflow.go`（SOP/门禁配置）、`internal/engine/`（运行时）、`internal/domain/run.go`（运行状态）。

**MODE-02 权限与项目角色（服务端强制）**
- 身份与项目角色：沿用 LoopForge 的 `users`、`platform admin`、项目 `owner / maintainer / member / viewer`（`internal/domain/project.go`、`internal/httpapi/project_write_access.go`），并新增“使用模式能力”授权。
- 能力清单至少包括：`request.submit`、`clarify.answer`、`standard.supplement`、`gate.approve_own`（含业务验收）、`summary.view`、`trace.view`（完整节点图/日志）、`productline.manage`、`version.manage`、`connector.manage`、`delivery.trigger`、`release.approve`、`role.edit`、`sop.edit`、`gate.edit`、`standard.simulate`、`standard.publish`、`standard.rollback`、`sandbox.edit`、`takeover`、`audit.full`、`audit.export`、`ops.handle`、`escalation.request`、`escalation.resolve`、`mode.manage`。
- 专有治理角色（可按公司实际合并，但权限可分离）：平台管理员、产品线负责人、流程/SOP 负责人、角色负责人、质量门禁负责人、合规/规则包负责人、零售规则维护者、知识库维护者、交付连接器/环境维护者、发布负责人。治理资产按资产范围授权（如某产品线/项目/规则包）；高风险标准变更需双人复核，且编辑者不能自批发布（GOV-07）。
- 授权粒度：按产品线/项目/资产范围授予；同一用户可在不同项目持不同模式权限；权限变更必须写审计（操作者、对象、前后值、时间、理由）。
- 服务端强制：所有写接口按能力校验，不得仅靠前端隐藏按钮；越权请求返回 403 并记审计；与 LoopForge 现有写接口权限表（`project_write_access.go`）保持同一风格。
- 默认映射建议：项目 `member` 默认 GDM 能力；`owner` 默认具备项目管理与 OGM 基础能力但标准发布仍需授权；`maintainer` 默认可编辑本域资产但不默认拥有全部发布/回滚/环境管理权；`viewer` 只读与摘要；`platform admin` 可兜底；均可由 `mode.manage` 调整并审计。交付形态管理（`profile.manage`）、契约豁免（`contract.waive`）与规则包编辑（`rulepack.edit`）为独立能力，默认只授予对应专有维护者。

**MODE-03 GDM 业务视图与摘要**
- 默认不展示节点图、脚本日志、原始堆栈、仓库/Playbook/环境适配器等技术配置；展示业务语言摘要：所属产品线与版本、当前阶段、下一步、等待谁、预计时间（有依据时）、已通过检查、未满足标准、需补充内容、待本人判断/验收项、测试环境访问入口（仅授权人可见）、PR/工单链接、验收结论。
- 摘要中的“门禁结论”必须由运行时门禁结果确定性生成（不是模型自由发挥）；模型可做业务语言改写，但不得翻转通过/未通过语义。
- **隐式治理解释器**：门禁失败/证据失效/契约失效时必须译为业务语言（“待您判断：退款积分回退分支未覆盖，需要补充测试用例或确认该分支不适用”），给出影响、可选决策与推荐动作，不展示节点日志、堆栈或规则编号堆砌；解释结构由确定性事实生成，模型只可做受约束改写，失败时回退为模板；解释不得改变门禁结论（GATE-10/UX-02）。
- GDM 只可查看本人负责或参与需求的摘要、验收包与审计摘要；技术预检失败统一转译为“交付通道暂未就绪”，内部技术细节只进入维护者待办（INTAKE-03）。
- LoopForge 依据：`internal/domain/run.go`（`GateResult` / `NodeRun` 状态）、`internal/domain/verification.go`、`internal/httpapi/runs.go`（run 详情查询）。

**MODE-04 OGM 编排治理控制面**
- 可管理：产品线与版本、角色（AgentDefinition）版本、LOOP 定义与版本、Playbook、节点门禁、验证门禁、规则包、交付参数与交付形态档案、交付连接器与环境引用、沙箱档案、执行机器绑定、模型/执行器策略与模型路由策略、契约图与失效记录查询、通知绑定、审计查询与导出、成本与度量、产线运营台。
- 所有配置修改产生不可变版本（`DefinitionRevision`、workflow/agent 版本号）；配置变更不影响已启动运行的快照。
- 治理资产的编辑、仿真、复核、发布、回滚按 GOV-07 受控变更流程执行。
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

**MODE-07 产品线/版本/连接器/交付记录的权限与审计**
- 产品线、版本、环境引用、交付连接器、外部交付记录、测试报告与验收包均受项目/产品线范围权限控制；GDM 只能看到本人参与需求的版本视图与验收包，OGM/维护者按授权查看与操作。
- 外部系统凭据（CI/CD Token、部署触发 Token、测试平台 Token、环境访问凭据等）由 `connector.manage`/`credential.edit` 管理，仅连接器服务在受控进程中使用；Agent 角色默认不直接持有外部交付系统写凭据。
- 所有版本状态变更、连接器/环境引用变更、交付触发、回调、回滚触发、验收包生成与访问（含测试环境 URL 访问控制）写入审计；平台不实现外部系统内部的部署/环境细节。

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
  - `type`：`agent`（角色执行）、`script`（shell/python 确定性脚本）、`approval`（人工审批）、`sop`（子 LOOP，引用 `sopWorkflowId`）、`delivery`（外部交付动作：通过连接器触发外部系统并等待证据）、兼容 `command`（旧脚本节点）。
  - 关键字段：`agentId`、`executorId`、`executionRunnerId`、`taskPrompt`、`nodePrompt`、`approvers`、`scriptLanguage`、`script`、`credentialEnv`、`executionScope`（run / repositories）、`artifactOutputs[]`、`joinRule`、`defaultTarget`、`rejectTo`、`onFailure`（fail / reject / human / loop）、`retryStrategy`（targeted_fix / full_redo）、`carryOver[]`、`maxAttempts`、`maxReworks`、`notifications`、`metricStage`；`delivery` 节点另有 `action`（integration_merge / deploy / test / rollback / custom）、`connectorId`、`environmentRef`、`externalAction`/`pipelineRef`、`parameters`、`expectedEvidence`（如部署成功、测试报告、健康结果）、`idempotencyKeyExpr`、`timeoutSec`。
  - 约束：agent/script/sop 节点可绑定执行机器；`delivery` 节点由平台交付连接器服务调用外部系统执行，不在模型沙箱中持有外部环境凭据，也不由平台内部实现部署/测试引擎；sop 不得引用自身；artifact path 必须为工作区相对路径且不得逃逸（LoopForge `validateNode`）。
- 边（`WorkflowEdge`）：
  - `when`：默认 `success`。
  - `condition`：`type = route`（匹配 `values` 路由标签）或 `type = artifact`（声明产物名 + JSON Pointer `pointer` + `equals`）；`defaultTarget` 仅在无条件匹配时生效；无匹配且无默认则节点失败。
  - 边必须构成 DAG；条件边导致的分支跳过（`skipped`）语义见 SOP-04。
- 运行配置要求（`WorkflowRequirement`）：LOOP 交付前需检查的能力清单（如 Git Token、MCP、沙箱、执行机器），在派发前以 checklist 呈现。

### 3.3 运行（Run）与节点运行（NodeRun）

- `Run.status`（可由 LoopForge 代码验证）：`running`、`waiting`、`succeeded`、`failed`、`cancelled`（另有暂停/取消请求标记 `pauseRequested` / `cancelRequested`、等待人工审批的节点级状态）；`queued` 等准入状态按实现约定补充。
- `NodeRun.status`：`pending`、`running`、`waiting_approval`、`pending_input`、`succeeded`、`failed`、`skipped`、`cancelled`。
- `NodeRun` 关键字段：`attempt`、`reworkCount`、`gateResult`、`routeDecision`、`output`、`outputTail`、`error`、`sessionId`、`activity`、`feedback`、`usage`、`toolCalls`、`startedAt/finishedAt`、`childRunId`。
- `Run` 关键字段：`workflowSnapshot`（冻结的 LOOP 定义）、`sandboxSnapshot`、`productLineId`、`versionId`、`deliveryContext`（连接器版本、外部环境引用与外部参数快照）、`nodes`、`events`、`telemetry`、`logs`、`artifacts`、`deliveryRecords`、`usage`、`toolCalls`、`humanContext`、`timing`、`revision`、`lease/owner/generation`。
- 一次运行固定：LOOP 版本、角色版本、门禁规则集版本、沙箱档案快照、交付参数档案、产品线/版本关联、连接器配置快照；运行中改配置不回溯影响在途运行（SOP-09）；外部系统返回的部署/测试事实按交付记录追加，不改写冻结定义。

### 3.4 门禁结果（GateResult）与路由结果（RouteDecision）

- `GateResult`（由 Agent 通过 `agentflow-gate` MCP 的 `submit_gate_result` 提交，或脚本/引擎产生）：
  - `decision`：`pass` / `rework` / `fail` / `human`；
  - `reason`（必填，≤4000 字符）、`actionRequired`（`human` 时必填）、`summary`、`findings[]`（`severity`、`title`、`evidence`，≤50 条）、`route`（字符串或字符串数组，仅在 `pass`/`human` 允许）。
  - 契约绑定：`inputContractDigests[]`（本次判定消费的契约及摘要）与 `validity`（`valid` / `stale` / `superseded`）。`validity=stale` 时即使原 `decision=pass` 也不得作为下游放行依据，必须按 CON 机制重验。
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

### 3.7 产品线与版本（ProductLine / Version）

- `ProductLine`（产品线）：交付与治理的顶层聚合单元。字段：`id`、`key`（稳定短码）、`name`、`description`、`status`（active/archived）、`ownerUserId`、`settings`（默认交付档案、默认 Playbook、默认规则集、默认通知等）、`createdAt/updatedAt`。
- 产品线与项目：一个产品线可关联多个项目/仓库集合（`productLineProjects`）；项目可归属一个主产品线（一期单归属，避免歧义）；项目仍可独立运行，但归属后继承产品线默认交付策略。
- `Version`（版本）：产品线下的发布或迭代单元。字段：`id`、`productLineId`、`name`、`code`、`kind`（release / iteration / hotfix）、`status`（planned / in_progress / in_test / acceptance / released / archived）、`startDate`、`targetDate`、`ownerUserId`、`description`、`releaseNotes`、`repoTargets[]`（每仓库的集成分支 `integrationBranch`、基线分支、测试环境映射）、`revision`。
- 需求/缺陷可关联 `productLineId` 与 `versionId`（需求创建时版本可选；GDM 可由系统推荐当前活跃版本或由产品/交付确认）；运行、PR/MR、部署、测试报告、验收包、交付摘要均带 `versionId` 以便按版本聚合。
- 版本状态可由事件驱动（需求进入测试/验收/已部署等），但人工可修正且写审计；版本不要求所有项目同时发布，允许多仓 PR/MR 独立交付后聚合到同一版本交付视图。

### 3.8 交付连接器、环境引用与外部交付记录（Connector / EnvironmentRef / DeliveryRecord / Evidence）

> 定位：集成、部署、环境、测试执行由外部系统（Git/CI/CD/环境平台/测试平台/发布系统）负责；RetailLoop 只维护连接器、外部环境引用、触发记录与证据，不实现部署引擎。

- `DeliveryConnector`（交付连接器）：连接外部系统的适配器。字段：`id`、`name`、`type`（git_integration / ci_cd / environment / test_platform / release / generic_webhook / mcp）、`projectId`/`productLineId` 范围、`endpoint`、`authCredentialRef`（加密凭据）、`actionMappings`（如触发部署、查询状态、取消、回滚、获取测试报告所需参数映射）、`callbackSecretRef`、`pollIntervalSec`、`timeoutSec`、`enabled`、`revision`。连接器可按产品线共享、按项目覆盖。
- `EnvironmentRef`（外部环境引用）：轻量登记外部环境的标识与访问信息，不管理集群/容器/资源。字段：`id`、`projectId`、`productLineId`、`name`、`kind`（dev/test/staging/prod，一期至少 test）、`externalSystem`、`externalEnvironmentId`、`baseUrl`、`connectorId`、`accessPolicy`（哪些角色/用户可见或访问）、`enabled`、`revision`。并发、隔离、清理、健康检查由外部系统负责；平台只传递幂等键/运行标识并展示外部状态。
- `DeliveryRecord`（外部交付/部署触发记录）：`id`、`projectId`、`productLineId`、`versionId`、`issueId`、`runId`、`nodeId`、`attempt`、`connectorId`、`action`（integration_merge / deploy / test / rollback / custom）、`environmentRefId`（可空）、`externalRunId`/`externalDeploymentId`、`externalUrl`、`status`（pending / dispatched / running / succeeded / failed / timed_out / cancelled / rollback_triggered）、`requestPayloadHash`、`commitSha`、`sourceBranch`/`targetBranch`、`reportRef`/`evidence[]`、`idempotencyKey`、`startedAt/finishedAt`、`operatorType`（system/human）、`operatorId`、`rollbackOf`。
- `DeliveryEvidence` / `TestReport`（外部证据）：由外部系统回调/轮询/报告链接取得，记录外部 ID、来源系统、版本/commit、环境、部署状态、健康检查结果、测试报告（通过/失败/跳过、失败用例、日志与截图/录像的 Artifact 链接）、证据哈希、采集时间。证据不可变，作为门禁与验收包唯一依据；平台不自行生成“部署成功/测试通过”事实。
- 回调与轮询：外部系统可通过签名 Webhook 回调（防重放、校验签名与来源）或由连接器轮询/查询；超时未回传进入等待/失败策略；外部状态与本地记录不一致时以可验证的外部证据为准并告警。

### 3.9 服务目录、分诊与验收包（ServiceCatalog / TriageDecision / AcceptancePackage）

- `ServiceCatalog`（服务目录）：按产品线/业务域定义可提交的交付类型（需求、缺陷、特定模板），绑定默认 Playbook、规则集、仓库集合、默认版本策略、审批角色与交付接口；产品/交付在 GDM 只需选择产品线与“提需求/报缺陷”。
- `DeliveryBinding`（交付执行绑定，区别于 CFG-02 的 `DeliveryProfile` 交付形态档案）：产品线/项目/版本级别声明“用哪个连接器执行集成/部署/测试、用哪个外部环境引用、需要哪些证据（部署成功+健康+测试报告）”；运行启动时冻结连接器与外部环境引用快照。交付形态档案（`DeliveryProfile`）负责声明“以何种交付形态交付”，并引用/驱动所需的 `DeliveryBinding`、规则包与合规角色。
- `TriageDecision`（分诊决策）：记录输入摘要、分类（requirement/issue）、匹配置信度、推荐产品线/项目/Playbook/版本/规则集、是否需人工分诊、分诊者（模型或维护者）、被采纳结果与理由；分诊结果写审计。
- `AcceptancePackage`（业务验收包）：由运行时确定性事实生成的一页式验收材料，字段见 DEL-04；包版本不可变，每次重新运行/部署/测试生成新版本，旧版本保留审计。
- `ChangeRequest`（需求基线变更）：记录运行中或验收前对范围/验收标准/业务规则的变更、提出人、审批、版本差异、对运行的影响（继续/重验/新开运行）。

### 3.10 契约与失效传播（Contract / ContractGraph / Invalidation）

- `Contract`（契约）：交付链路上可版本化、可摘要校验的输入/输出约定。类型至少包括：`requirement`（需求基线/验收标准）、`spec`（规格/设计/接口与数据契约）、`artifact`（代码/产物/PR 提交）、`test`（测试用例与测试报告）、`evidence`（门禁/部署/健康/验收证据）、`policy`（规则包/交付形态/合规基线/交付参数）。
- `ContractNode`：`id`、`type`、`scope`（产品线/版本/需求/运行/节点）、`version`、`digest`（内容摘要）、`status`（active / superseded / invalidated）、`owner`、`metadata`（如 commit、环境代次、规则包版本、交付形态版本）。
- `ContractEdge`：`fromContractId` → `toContractId`，关系类型 `derives` / `consumes` / `validates` / `configures`；表示下游节点、产物、门禁证据或审批依赖该上游契约。
- `InvalidationRecord`（失效记录）：`rootContractId`、触发原因（需求/规格/代码/测试/规则包/交付形态/环境/人工失效）、传播路径、强度（`hard` 强制失效 / `soft` 需复核）、受影响资源（节点/证据/审批/验收包）、处理动作（`revalidate` / `waive` / `reject` / `new_run`）、处理人/时间与结果。
- **失效传播**：上游契约产生新版本或摘要变化时，沿 `ContractEdge` 向下游传递，影响范围默认保守（无法精确判定时全下游失效），可按声明的 `impactScope` 收敛到最小受影响子图；传播幂等、环安全、可审计，并记录完整传播路径。
- **门禁语义**：任何门禁结果、人工审批、外部交付证据与验收包都必须记录其输入契约摘要；校验时若当前有效契约摘要不匹配，结论转为 `stale`，不得放行下游、不得作为验收依据。`stale` 只能通过重验（重新执行门禁/测试/部署验证）、经授权的豁免（`contract.waive`，不适用于法定/等保强制门禁）或新开运行解决。
- **人工审批失效**：签字/验收绑定当时的需求基线、规则包与关键证据摘要；这些输入变化后原审批自动失效，高影响变更需重新 Step-Up 签字，不得拿旧签字放行新内容。
- **跨运行与版本传播**：需求基线 `revalidate`/`new_run` 时，关联运行的旧证据保留审计但不再有效，验收包旧版本 `superseded`，版本交付视图显示“需重验/阻塞”及原因。

---

## 4. 详细功能需求

> 每条需求的“验收要点”用于测试与验收；除非特别说明，均要求服务端强制、失败可审计、对 GDM 用户以业务语言呈现。

### 4.1 需求接入与澄清（REQ）

**REQ-01 需求/缺陷实体与来源**
- 平台可创建 `kind = requirement | issue` 的需求，必填：产品线、标题、描述、优先级；项目、版本、涉及仓库集合、验收标准、附件、关联需求可选（产品线/项目/版本可由服务目录与自动分诊带出，GDM 不要求手工填写技术字段）。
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
- 产品线/项目维护命名化的 `SOPPlaybook`（如“完整需求”“缺陷修复”“交付到测试环境并验收”），每个 Playbook 是有序的 `IssueSOPBinding` 列表（`workflowId`、`order`、`assigneeUserId`、`dependsOn`、`handoff`），并可声明默认交付终点（至少包含测试环境部署与测试，见 DEP）。
- 需求创建/编辑时可选择 Playbook 或显式绑定 LOOP 链；GDM 用户不直接编辑或选择节点级配置，由服务目录/分诊推荐默认 Playbook（INTAKE-01/02）；`SOPMode = none` 仅用于明确不进入交付流水线的需求，且不得标记为已交付。
- 支持 `handoff` 指定需求步骤间交接的产物/清单；澄清与需求分析结果作为上下文传入下游（LoopForge `internal/domain/issue_sop.go`）。
- 验收要点：修改项目 Playbook 不改变已绑定需求的显式 `sopBindings`；可由 `resolveSOPBindings` 规则解释继承关系。

**REQ-05 澄清问答与标准补充**
- 需求进入运行前可执行澄清：生成结构化问题（`id`、`question`、可选 `options`、是否必填），记录 `clarification.history`、`questions`、`status`（analyzing / in_progress / ready / needs_user / failed 等沿用 LoopForge）。
- 用户（GDM 或 OGM）可回答、跳过、补充业务规则/验收标准/合规基线/覆盖要求与附件；澄清结论与补充标准版本化写入需求基线并作为后续门禁依据。派发前的补充进入新运行快照；已派发运行中的修改按 REQ-09 变更控制处理，不静默改写既有快照与门禁证据。
- 澄清结果可写回 TAPD/Jira（评论/字段按 SYNC 规则）；`writeBackStatus` 可查（pending/succeeded/failed/skipped）。
- 验收要点：未解决的必填澄清问题阻塞派发（或在预检标明）；补充的标准可被门禁脚本/评审提示引用；澄清报告者（用户）无 OGM 权限时也无法直接改门禁配置。

**REQ-06 依赖、父需求与自动派发**
- 支持 `dependsOn`（同项目需求）与 `parentId`：父需求在所有子需求完成前不可启动 LOOP（集成验收场景）；新需求入队时若依赖未满足则保持待触发。
- `autoDispatch` 开启时，前置条件满足后由平台自动派发绑定的 LOOP。
- 验收要点：依赖未完成时手动派发返回可理解提示；依赖完成后自动派发生效并记录审计。

**REQ-07 派发前检查（Preflight）**
- 派发 LOOP 前检查：需求字段/产品线与版本/仓库绑定、执行器凭据（或平台共享 Key）、Git 凭据/主机可访问、所选沙箱可用、执行机器在线且支持驱动、工作流声明的 `requirements[]`、审批人可解析、外部测试环境引用与交付连接器已配置且可用、连接器凭据有效（必要时由外部系统报告环境可用）。
- 检查结果以 checklist 返回（`/api/issues/:id/dispatch-preflight` 与 `/api/runs/preflight` 可参考 LoopForge 路径）；缺失项给出可执行的修复指引，不在中途失败后才暴露。
- 面向 GDM 的预检结果转译为业务语言：“交付通道已就绪 / 交付通道暂未就绪，已通知流程维护者（负责人、预计处理）”，原始技术项只进入 OPS-01 维护者待办。
- 验收要点：缺凭据/缺机器/缺审批人时，在派发前即拒绝并说明原因；修复后可直接重试，不需要重建需求。

**REQ-08 需求派发与运行关联**
- 派发运行写入 `issue.latestTaskId`/运行关联，并固化 `productLineId`、`versionId`、`deliveryContext`（连接器与环境引用快照）；运行结束按结果回填需求状态与交付物链接（PR/MR、外部部署记录、测试报告、验收包）；支持从需求直接跳转流水线视图（OGM）或验收包/交付摘要（GDM）。
- 需求（及其所有运行、PR/MR、部署、测试与验收）计入产品线/版本交付视图与成本统计。
- 验收要点：同一需求多次运行可按时间线查询；每次运行的产出的 PR/工单/部署/测试报告可回溯到需求与版本编号。

**REQ-09 需求基线变更控制（运行中与验收前）**
- 范围/业务规则/验收标准在派发后发生变更时，必须通过“变更请求”（`ChangeRequest`）提交：说明变更内容、原因、提出人、影响范围、期望生效方式。
- 变更审批后按确定性策略处理：① 仅影响后续节点且不改变已通过门禁结论 → 写入版本化 `humanContext` 并通知当前运行；② 影响已通过门禁/已完成产物/验收标准 → 触发受影响节点重验或新开运行，不篡改既有门禁证据；③ 已进入验收/测试 → 在验收包中展示新旧版本差异并重新生成验收包。
- 验收要点：运行中变更全程留痕；未审批的变更不进入运行上下文；验收人能看到“提交时标准 vs 当前标准”的差异与审批记录。

### 4.2 产品线、版本与服务目录（PL / INTAKE）

**PL-01 产品线管理**
- 支持创建、编辑、归档产品线；维护负责人、关联项目/仓库集合、默认交付参数档案、默认 Playbook、默认规则集与通知。
- 产品线是治理授权（GOV-07）、版本聚合、版本交付看板与运营统计的顶层范围；跨产品线数据默认隔离，除非授权。
- 验收要点：一个产品线可关联多个项目；归档产品线不可新建需求/版本但历史可查；产品线配置变更审计并可回滚。

**PL-02 版本（发布/迭代）管理**
- 支持在产品线下创建版本：类型（release / iteration / hotfix）、起止/目标日期、负责人、关联仓库集成分支与测试环境映射、版本说明；支持状态流转 `planned → in_progress → in_test → acceptance → released → archived`。
- 需求/缺陷可关联版本；支持按版本查看需求清单、各仓 PR/MR、测试环境部署、测试报告、验收结论、门禁结果与风险，形成“版本交付视图”。
- 版本状态与交付就绪度由确定性规则汇总（如：存在未通过门禁的需求、测试环境部署失败、未完成验收 → 显示未就绪及原因）；人工结论与自动汇总分开展示。
- 验收要点：版本未就绪原因可下钻到需求/运行/部署/测试；同一需求跨仓 MR、部署、测试报告均汇总到同一版本视图；版本归档后不可新增需求，历史可查。

**PL-03 产品线与版本的业务视图**
- GDM 提供业务语言的“产品线 → 版本”视图：当前版本、我的需求、交付进度、待我验收、已交付内容；不暴露项目/节点/环境适配器等内部配置。
- OGM 提供产品线/版本管理、版本就绪度、跨项目依赖、容量与失败分布、按版本下钻运行与部署。
- 验收要点：产品/交付可在一屏内看到“本版本哪些需求已可验收/已验收/有风险”；越权用户不可见其他产品线数据。

**INTAKE-01 服务目录与零配置入口**
- 按产品线/业务域配置服务目录：可提交类型（需求/缺陷/专项交付）、业务描述模板、默认 Playbook、默认规则集、默认仓库集合、默认版本策略、默认验收角色、默认通知。
- 产品/交付在 GDM 只需选择产品线与“提需求/报缺陷”，填写业务语言描述与附件；项目、仓库、LOOP/Playbook、沙箱、环境、审批人、规则集由系统自动匹配，不需用户填写技术字段。
- 若产品线有多个项目或当前版本不明确，系统给出业务语言选项（如“产品 A 2.0 版本 / 未确定，由系统推荐”）并按规则默认当前活跃版本。
- 验收要点：非技术用户在不打开任何 OGM 配置页的情况下，可完成从提交到验收的全程；界面不出现仓库名、Playbook、节点、环境适配器等术语（除授权下钻）。

**INTAKE-02 自动分诊与兜底**
- 对 GDM 输入自动分类（需求/缺陷/咨询/重复项）并推荐产品线、项目、Playbook、版本与规则集；低置信度、缺关键信息或跨产品线冲突时，不硬派发。
- 缺信息用结构化业务问题澄清（REQ-05）；无法确定时生成“待维护者分诊”待办并通知对应负责人；维护者可确认/改派并沉淀分诊规则。
- 分诊决策、置信度、人工修正、最终派发对象写入审计；分诊质量纳入度量（自动分诊准确率、人工改派率）。
- 验收要点：典型缺陷/需求无需人工分诊即可派发；异常输入不会静默进入错误产线；人工改派结果可追踪且用于优化规则。

**INTAKE-03 通道健康与维护者待办**
- 派发前/运行前对交付通道做健康检查：仓库访问、执行器凭据、Runner 在线与驱动、沙箱、外部测试环境引用与交付连接器可达、连接器凭据有效、外部系统报告的环境/并发可用性、审批人可解析、通知可用。
- 面向 GDM 只展示业务化状态与可行动作（重试/联系负责人/等待）；技术细节生成维护者待办（关联产品线、环境、项目、责任人、SLA），支持一键重检与修复指引。
- 维护者可配置主动巡检与到期提醒（凭据到期、Runner 离线、环境健康失败）；通道异常不静默失败、不跳过测试环境部署。
- 验收要点：通道不可用时 GDM 看到明确业务提示且不暴露堆栈/凭据信息；维护者收到待办并能重检；故障恢复后需求可继续。

### 4.3 角色管理与职责分离（ROLE）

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

**ROLE-07 专有维护者角色体系（专人维护流程/标准/规则/连接器）**
- 平台预置并可按组织裁剪以下维护者职责（与业务审批、研发执行角色分离）：
  - **流程/SOP 维护者**：维护 Playbook、LOOP 模板、节点编排与条件路由；不直接替业务验收签字。
  - **角色/提示词维护者**：维护 AgentDefinition、技能与工具授权；变更经仿真与受控发布。
  - **质量门禁负责人**：维护门禁类型、断言、独立评审角色与门禁策略；对门禁逃逸复盘负责。
  - **零售规则维护者**：维护零售业务分支与多租户隔离规则包（价格来源、优惠叠加、库存锁定、支付回调幂等、履约分配、售后退款、结算入账等）。
  - **合规/等保与数据分类负责人**：维护等保 2.0 最新控制项、数据分类分级与数据不出域规则包；对强制合规门禁与豁免负最终责任。
  - **知识库维护者**：维护产品线私有组件库、业务术语、零售领域规则、历史案例与知识版本；审核知识条目来源与时效。
  - **交付连接器/环境维护者**：维护 CI/CD、部署、测试、发布连接器与环境引用、通道健康与凭据轮换；处理 OPS 通道异常。
  - **模型网关管理员**：维护模型供应商目录、路由策略、配额、脱敏与降级策略；不绑定单一供应商。
- 所有维护者角色通过 OGM 受控变更（GOV-07）发布资产；资产变更需复核、可灰度、可回滚；维护者角色不能自行修改自己的审计记录、不能自动获得业务验收签字权。
- 维护者需有备份人与交接清单（资产范围、发布窗口、回滚方法、通道健康责任人）；运营台可将异常分派到对应维护者并按 SLA 跟踪（OPS-01）。
- 验收要点：每类治理资产有明确所有者与备份人；无主资产/过期凭据/离线 Runner 在运营台可见；维护者变更资产留审计且无法自批高危发布。

**ROLE-08 私有上下文知识层维护（组件库/术语/零售领域规则）**
- 平台提供产品线级知识资产：私有组件库清单与用法、业务术语表、零售领域规则（价格来源、优惠叠加、库存锁定、支付回调幂等、履约分配、售后退款、结算入账）、历史交付案例与常见缺陷模式、测试数据约束。
- 知识条目字段：`id`、`productLineId`、`kind`（component/glossary/rule/case/constraint）、`title`、`content`、`applicableScope`、`sourceRef`、`ownerUserId`、`status`（draft/active/deprecated）、`effectiveFrom/To`、`revision`。
- 知识来源可为仓库文档、产品/业务规范、事故复盘或人工录入；禁止把接口令牌、生产个人数据或未脱敏客户数据写入知识库。Agent 仅通过只读知识库代理/MCP 检索，引用需带来源；知识注入不改变门禁结论，只作为上下文依据。
- 知识更新走受控变更与版本快照；运行使用启动时固定的知识版本；知识条目可被标记过期，过期条目默认不注入或带警示。
- 验收要点：知识条目可追溯到来源与负责人；同一需求在不同知识版本下可复现；私有知识不随开源发布；知识引用在交付摘要中可查。

### 4.4 LOOP 编排与执行语义（SOP）

**SOP-01 LOOP 定义、发布与模板**
- LOOP（WorkflowDefinition）保存在目录：支持草稿、发布、归档；保存/发布产生版本号与修订；历史版本可 diff、可回滚（回滚需 OGM 权限并审计）。
- 支持平台通用模板（如后端交付、前端交付、缺陷修复）复制到项目；模板版本随复制记录 `sourceTemplateVersion`。
- 验收要点：归档 LOOP 不可启动运行（返回 409 提示恢复或另选）；已启动运行继续使用快照中的旧版本完成。

**SOP-02 节点类型与执行语义**
- `agent`：在隔离沙箱内以绑定执行器调用角色，向 `ModelContext` 注入上游产物/门禁结果/项目规范/反馈，进行自修正迭代；结束时必须提交结构化终态（`submit_gate_result` 或平台等价机制）。
- `script`：确定性 shell/python 检查或转换脚本；无需 AI；可声明 `executionScope=run|repositories` 与 `credentialEnv`（平台凭据注入环境变量，不落盘）；失败按 `onFailure`。
- `approval`：人工审批节点；节点到达后状态 `waiting_approval`，等待授权审批人通过/打回；不占 Agent 沙箱资源；支持配置审批人（HUM-01）。
- `sop`：引用子 LOOP（`sopWorkflowId`），有显式输入/输出契约与变量作用域；子运行/子容器与父运行关系可追踪（`childRunId` 等）；不得自引用，嵌套层数沿用平台限制（NFR-01）。
- `delivery`：确定性外部交付动作节点，由平台交付连接器服务触发外部系统（Git/CI/CD/环境/测试平台）执行，禁止模型直接执行；按 `action` 支持集成合并、测试环境部署、完整测试、回滚与自定义动作；平台负责触发、等待、证据校验与幂等，不实现外部部署/测试引擎。
- `command`：旧版命令节点，等价于 shell script（兼容保留）。
- 验收要点：所有节点类型均可在同一 LOOP 串并行组合；script/delivery 节点不产生 LLM 调用；approval 节点无模型用量；delivery 节点未取得外部成功证据不得进入验收/下游。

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
- 运行启动时冻结 `WorkflowSnapshot`（含节点配置、`sandboxSnapshot`、角色引用版本、路由角色指纹、执行器默认值、门禁规则集版本、交付参数档案、`deliveryProfileSnapshot` 与参数激活清单、知识库/规则包版本、初始契约摘要）。
- 运行中修改角色/LOOP/门禁/沙箱/执行机器绑定，不影响在途运行；恢复、重试、打回都使用原快照。
- 需要换配置时启动新运行；审计记录快照版本与哈希，可回放当时配置。
- 验收要点：运行中修改 LOOP 并保存，不改变正在等待审批的运行；重试仍使用原快照（除非显式启动新运行）。

**SOP-10 运行控制操作**
- 支持：按节点重试、对出于审批等待的节点通过/打回/拒绝重试（decline-retry）、暂停/恢复、取消、从任意节点“刷新 SOP”/重跑（若产品启用）、跳转/接管工作区。
- 针对外部交付动作的控制：重试触发外部部署/测试（幂等）、触发外部回滚、重试集成合并、查看外部任务链接与测试报告；操作需 `delivery.trigger` 或对应 OGM 能力，记录审计。
- 控制操作权限：审批动作按 HUM-01 校验；暂停/取消/重试需项目写权限与映射到 OGM 的对应能力；操作全部写审计与运行事件。
- 取消/暂停与并发决定冲突时（例如用户同时点通过），以服务端状态机与修订号裁决（返回冲突错误而不是双写）。
- 验收要点：并发奖励/并发审批只生效一个；取消后不再对外部产生付费调用；恢复不重跑已完成上游。

### 4.5 门禁与独立评审（GATE）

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
- 已通过的门禁结果若因契约失效被标为 `stale`，按“未通过”处理：不得放行下游，由契约传播逻辑触发重验或转人工确认，不因 `stale` 自动重跑整个运行。
- 验收要点：失败后状态、原因、命中规则、证据可在运行详情与实际事件中查到；不会直接跳过门禁流转。

**GATE-05 门禁不可绕过与自审禁止**
- 服务端强制：GDM 与 API 均不提供“跳过门禁/跳过检查”入口；越过引擎试图直接修改节点状态或产物的请求一律拒绝并记审计。
- 独立评审节点必须为非生成者角色；生成节点不能给自己的产物签核（ROLE-06）。
- 交付模式下不可修改 LOOP、门禁、角色、交付参数。
- 不提供“用新结果覆盖旧门禁历史”的接口；重验生成新版本结果，旧结果保留并标注 `stale`/`superseded`。豁免（`contract.waive`）是受控例外而非跳过门禁：必须写明理由、范围、有效期，且法定/等保/强制安全合规门禁不可豁免。
- 验收要点：越权 API 调用返回 403/409 并产生审计；同一 Agent 评审自己产物被拒绝。

**GATE-06 MR 门禁**
- `mode=mr` 校验：对于每个有推送工作分支且包含新提交的仓库，托管平台存在从该工作分支到运行目标分支（集成分支或配置的目标分支）的 MR，且 MR 包含该分支的推送 tip（LoopForge `VerificationModeMR` 注释）。
- 门禁只证明 MR 存在与包含变更，不等同合并；Agent 不得自动合并到主分支。
- 合并到集成分支由 DEP-01 确定性动作按策略执行；主分支合并与生产发布另需人工门禁（DEP-05）。
- 验收要点：无 MR/目标分支不匹配/未包含 tip 时门禁失败；通过后摘要显示 MR 链接与目标分支。

**GATE-07 独立评审门禁**
- 在 LOOP 中通过独立评审角色节点实现；评审输入包含待评审产物、验收标准、规则集与上游门禁结果；评审输出结构化 `GateResult`（findings 应可指向文件/行/证据）。
- 独立评审角色不得与生成者共享同一 Agent 身份；评审不能由同一执行会话自评。
- 验收要点：评审发现项可被后续开发节点作为 `feedback` 注入；通过/打回均可审计。

**GATE-08 合规与零售规则集（可配置规则包）**
- 规则包以声明式配置/脚本检查器/独立评审检查清单接入，不写死流程；这是 RetailLoop 的核心自研资产（开源与通用编排不会替公司写），由零售规则维护者/合规负责人按 GOV-07 受控维护。
- 规则包元数据：`rulepackId`、`version`、`industry`（retail 等）、`profileSelectors`（适用的交付形态参数）、`rules[]`（`ruleId`、`severity`、`gateType`、`evidenceRequirements`、`waivable`）、`enabled`、`owner`。规则包版本与命中的规则 id 写入运行快照、门禁结果与审计。
- **零售业务分支覆盖规则（首批核心，规则包可持续扩展）**：
  - **价格来源**：价格必须来自价格中心/主数据或声明的可信来源；禁止硬编码价格或由前端直接传价；校验币种、精度、税率与改价留痕。
  - **优惠叠加**：校验优惠叠加/互斥/优先级/封顶/门槛、优惠分摊与舍入、会员价/券/活动组合，防止负价或超额优惠。
  - **库存锁定**：下单/支付前锁定库存、超时释放、并发防超卖、取消与退款回补、锁与事务边界。
  - **支付回调幂等**：回调验签、订单/金额/币种校验、重复回调幂等、状态机单向流转、乱序回调处理与对账补偿。
  - **履约分配**：仓/门店分配、拆单合单、缺货替代与履约状态同步的适用分支。
  - **售后退款**：退款不超过实付、部分退款、积分/优惠券/库存回退、退款幂等、审批与审计、原路退回。
  - **结算入账**：账务分录、对账、手续费、结算周期与冲正分支。
  - 每条规则须声明所需测试证据（如正/反向用例、契约测试、并发测试）；缺失记为门禁失败并列出缺失项，不以“模型认为已覆盖”替代可验证证据。
- **多租户/数据域隔离检查**（被交付业务系统的检查项，不表示 RetailLoop 自身采用多租户）：租户上下文传递、查询与写入数据过滤、缓存键隔离、异步任务租户边界、导入导出隔离、跨租户访问反向测试。
- **私有化等保 2.0（最新）与数据分类分级/数据不出域检查**：访问控制、身份认证、日志留存与审计、传输/存储加密、敏感数据路径与脱敏、数据保留删除策略；高敏感数据强制进入含合规检查与人工合规签字的路径；校验模型调用与遥测不把受限数据发送至域外服务（支持内网/私有化模型）。
- 规则包可由交付形态参数（CFG）选择激活：不同交付形态自动加载对应规则集、脚本验证项与合规角色；强制合规规则不可被交付形态关闭。
- 验收要点：启用合规规则包后运行自动加载对应检查并触发合规人工签字；缺失分支的测试用例提交会被拦截并给出缺失列表；每个发现项带规则 id/版本、证据位置与可执行修复建议（业务化表达见 GATE-10）。

**GATE-09 部署与测试门禁**
- 测试环境部署成功且健康检查通过是进入业务验收的前置门禁；集成/端到端测试套件必须执行并产出测试报告，失败项按规则打回开发/测试节点或转人工。
- 部署/测试证据必须关联到 `Deployment`、`TestReport` 与运行/版本，并记录输入契约摘要（提交 SHA、测试环境被引用代次、测试套件版本、规则包与交付形态版本）；测试环境未部署、健康检查失败、必测套件未执行或报告缺失时，不得生成“可验收”结论。
- 环境重新部署、环境配置/代次变化、测试套件或规则包版本变化时，旧部署/测试证据自动 `stale`，需按 CON 机制重验；不能拿旧环境报告为当前提交背书。
- 验收要点：部署失败/健康检查失败/测试套件缺失均阻断验收；验收包只引用与当前提交/部署/规则版本一致的测试证据；证据失配时显示 `stale` 与重验入口。

**GATE-10 隐式治理解释器（业务化门禁反馈）**
- 目标：把门禁失败、证据失效与契约失效翻译成产品/交付人员可理解、可决策的业务语言，而不是暴露节点日志、脚本堆栈、规则编号堆砌或内部节点图。
- 输入：结构化 `GateResult`、命中规则 id/版本、finding、验收标准、契约失效记录、业务术语表；输出 `BusinessGateExplanation`：`title`（一句话结论）、`businessImpact`（对业务/交付的影响）、`whatWeNeed`（需要谁补充什么）、`options[]`（可选决策）、`recommendedOption`、`evidenceLinks`、`severity`、`sourceFingerprint`。
- 典型输出示例：“待您判断：退款积分回退分支未覆盖，需要补充测试用例或确认该分支不适用。”可选项为“补充测试用例”（路由回测试/开发节点）或“确认该分支不适用”（需填写理由并经授权审批 + Step-Up，生成受控豁免记录；强制合规规则不可豁免）。
- 生成约束：结论与可选动作由服务端根据确定性规则/模板生成（每种 finding code 有业务语言模板），模型仅可在不改变语义的前提下润色；模型不可用或输出不合规时回退为确定性模板。解释器不得翻转 `pass`/`fail`/`stale`，不得隐藏发现项或降低严重级。
- GDM 展示只含业务摘要、证据链接与可选动作；技术细节、日志、节点信息保留在 OGM。用户选择必须回传对应的 `sourceFingerprint`，防止对旧解释执行新动作。
- 验收要点：门禁失败后 GDM 看到业务语言与可执行选项且无堆栈/日志；选择“补充测试用例”后正确打回并重跑；选择“确认分支不适用”需授权与 Step-Up 且留审计；伪造/过期选择被拒绝；模型改写尝试翻转结论被服务端拦下并记审计。

**GATE-11 契约失效下的门禁有效性**
- 所有门禁结果、人工审批、外部交付证据与验收包必须记录 `inputContractDigests[]`（需求基线、规格/设计、代码提交、测试套件/报告、环境代次、规则包版本、交付形态版本等）。
- 门禁求值时由 `EvidenceValidator`/`ContractValidator` 校验当前有效契约摘要：只要任一必需输入摘要不匹配，原 `pass` 结论即标为 `stale`，不得放行下游或进入验收；`stale` 结果保留历史但不计入“已通过”。
- 失效后由契约传播逻辑计算最小受影响子图并触发重验（重跑对应门禁/测试/部署验证）；无法确定影响范围时保守全下游重验。豁免仅适用于非强制规则且需授权、理由、范围与有效期。
- 验收要点：门禁通过后修改需求基线、规则包、交付形态或重新部署环境，原门禁/证据变为 `stale` 并阻断下游；重验通过后才恢复；旧结论与失效原因在审计和版本视图中可查。

### 4.6 人工协同、通知与移动审批（HUM）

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
- 通知模板支持“待审批/待验收/测试环境就绪/部署失败/测试失败/失败/恢复/交付完成/建议升级/通道异常”等事件；GDM 通知用业务语言，不泄露堆栈与内部配置，并带移动端深链。
- 验收要点：通知状态、重试与最终投递可查；未绑定通知时待办仍可在平台查看。

**HUM-08 产品/交付验收工作台与业务验收**
- 提供 GDM 验收工作台：我的待验收、我提交的需求、当前阶段/下一步/等待对象、验收包预览、验收历史；支持按产品线/版本筛选。
- 业务验收动作：通过（accept）、打回（reject + 业务反馈/期望补充）、转维护者处理（非技术问题）；通过/打回均需 Step-Up 二次认证，支持移动端。业务验收与 OGM 技术审批分离记录，不相互替代。
- 打回反馈进入打回目标节点的 `feedback`/`humanContext`；通过后生成验收结论并回写 TAPD/Jira，进入版本交付视图；未部署测试环境或测试报告缺失时不可标记验收通过。
- 验收要点：产品/交付人员可在移动端基于验收包完成 Step-Up 验收；未通过门禁/部署运行无法被验收；验收结论与操作人、时间、认证方式可审计。

**UX-01 GDM 工作台与业务语言体验**
- 页面集至少包括：服务目录/提交页、澄清问答页、我的需求/进度页、验收包/验收页、待办/通知页、历史与检索；支持桌面与移动浏览器响应式。
- 统一业务语言状态文案（如“需求分析中 / 开发中 / 测试环境部署中 / 完整测试中 / 待您验收 / 已交付 / 需补充信息 / 已打回”），标明下一步、等待对象与可执行动作；不展示节点图、脚本日志、堆栈、环境适配器等术语。
- 错误与空态必须有明确下一步（重试、补充信息、联系维护者）；支持中文优先/英文切换、键盘可达、对比度与触控友好；敏感值按数据分类脱敏。
- 验收要点：产品/交付非技术用户可在 30 分钟内完成首次提交与首次验收（不含系统处理时间）；界面不出现内部技术术语；核心流程在移动端可用。

**UX-02 隐式治理反馈与业务决策交互**
- GDM 页面以业务语言展示门禁/契约失效的 `BusinessGateExplanation`（见 GATE-10）：一句话结论、业务影响、需要谁补充什么、可选决策（如“补充测试用例”“确认该分支不适用”“转维护者处理”）、推荐动作与证据链接；不展示规则编号堆砌、日志或堆栈。
- 证据失效时明确展示“之前的验证依据已因需求/规则/环境变化失效，需要重新验证”，并展示重验进度与预计下一步；不允许在失效证据上点击“验收通过”。
- 业务决策提交需携带解释指纹（`sourceFingerprint`）与当前需求/运行版本，防止在过期页面误操作；涉及豁免、验收通过、打回与高风险操作时校验 Step-Up 与权限，结果写审计并同步到 OGM 与运营台。
- 验收要点：非技术用户能理解失败原因并完成至少一种可选动作；过期解释上的操作被拒绝并提示刷新；移动端可查看解释、证据链接并完成受控决策。

### 4.7 工作区、沙箱与执行机器（WS）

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

### 4.8 执行器、模型与工具/知识库（EXE / TOOL / KB）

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

**EXE-03 薄模型治理网关（路由、配额、审计、脱敏）**
- 在 LoopForge 模型适配器之上提供一层**薄治理网关**（不重写模型调用协议）：统一模型目录、供应商配置、路由策略、配额、审计、脱敏、成本归因与熔断降级；供应商与模型实现可插拔，禁止绑定单一供应商。
- 路由维度：任务类型/角色要求、数据敏感级与合规形态（如数据不出域时只允许内网/私有化模型）、成本预算、时延、模型可用性与灰度策略；支持主备与失败切换，但切换需保持同一角色契约与门禁语义。
- 配额与治理：按项目/产品线/用户/角色/运行配置 token/调用/费用限额；超限阻断并提示，不静默降级到未授权模型；高风险或敏感数据请求可强制脱敏/遮蔽后再发送；网关记录每次路由决策、模型/版本、调用结果、成本与脱敏摘要（不含明文敏感值）。
- 审计与可解释：每次调用可追溯到执行器、模型、凭据归属、路由策略版本与用量；模型不可用/被限流/被合规策略拒绝时返回可读错误并记录审计，不得伪造响应。
- 边界：不自研基础模型、不做模型训练平台、不追逐私有化模型与前沿模型的代差；模型层以采购/复用开源为主，网关保持“薄”且只做路由与治理。
- 验收要点：切换供应商/模型不改变 LOOP 与门禁结果；数据域受限时请求只能走允许的模型路由；配额超限阻断且可审计；网关故障时 fail-closed 并给出业务化错误。

**EXE-04 执行器与沙箱复用约束**
- 直接使用 LoopForge 已适配的编码 CLI（Codex、Claude Code、CodeBuddy 等）及其事件归一化、会话恢复、隔离 HOME、模型目录能力；RetailLoop 只增加执行器可用性预检、角色绑定与错误转译，不再造执行器适配层。
- 直接使用 LoopForge 的 Docker/Native 沙箱、资源配额、只读根文件系统、网络禁用与 Runner 租约/调度；RetailLoop 不实现容器运行时、调度器或沙箱驱动，只按交付形态选择既有沙箱档案。
- 执行器/沙箱缺口作为平台工程问题由维护者升级处理，不以“关闭沙箱隔离/放宽网络”作为交付加速手段。
- 验收要点：新增执行器仅需 LoopForge 适配器或配置扩展，RetailLoop 编排与门禁无需改动；沙箱策略变更走治理变更并可审计。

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

**KB-02 私有上下文知识层（公司护城河，自研运营）**
- 在 LoopForge 知识库连接器与只读 MCP 之上，建立产品线级私有上下文知识：私有组件库、业务术语表、零售领域规则、历史交付案例、测试数据约束与常见缺陷模式（条目模型见 ROLE-08）。
- 知识以版本化快照注入运行：节点/角色可声明消费的知识集合；平台按产品线/角色/交付形态检索并有权限过滤；运行详情记录知识版本与引用清单，保证复现。
- 知识 curation：由知识库维护者按 GOV-07 受控变更发布；支持过期标记、来源引用、冲突标注与废弃；Agent 不得自动把未经审核的结论写回知识库（可生成提案供维护者审核）。
- 隐私与边界：禁止存储凭据、密钥、生产个人数据与未脱敏客户数据；受限数据按分类分级过滤；开源发布只带框架与脱敏示例，不带公司私有知识。
- 验收要点：同一需求在知识版本变化后可追溯到差异；未授权知识不被检索；知识引用不改变门禁通过/失败结论；维护者可审核并回滚知识版本。

### 4.9 交付与外部跟踪器（DEL / SYNC）

**DEL-01 Git 托管与交付**
- 支持 GitHub、GitLab（HTTPS/SSH），兼容平台 Git 凭据；默认分支与集成基线（`integrateBranch`）由产品线/版本/仓库配置。
- Agent 只能创建 PR/MR，不自动合并到主分支；推送目标为仓库工作分支；合并到集成分支由确定性 `delivery` 动作通过外部系统按 DEP-01 触发（不持有主分支合并权）；主分支合并属于受控人工流程（DEP-05）。
- 验收要点：未经授权不能向默认分支推送；推送/分支/集成合并记录可追踪到运行、需求与版本。

**DEL-02 多仓 PR/MR 与交付状态**
- 多仓需求为每个仓库生成独立 PR/MR（`DeliveryMR` 列表），并聚合为需求级交付状态（`deliveryMrState`：opened / integrated / merged / closed / reopened 等）与版本级交付状态。
- 系统记录 MR 链接、目标分支、提交 tip、状态与最近同步时间；重复同步不产生重复 MR；已关闭/合并 MR 的行为按仓库托管平台返回处理并记审计。
- 验收要点：一个需求关联两个仓的两个 MR，需求详情与版本视图展示聚合状态并可跳转到各 MR。

**DEL-03 交付物与交付摘要**
- 交付物至少包含：需求规格摘要（业务语言）、门禁结果摘要（通过/未通过项与证据）、待人工判断项、PR/MR 列表与链接、**集成分支合并记录**、**测试环境部署记录与访问信息**、**测试环境集成/端到端测试报告**、验收包与验收结论、运行摘要/审计摘要（如需）、遗留风险与后续事项。
- 摘要中的门禁结论由运行时结果确定性生成；模型改写不能改变事实；产出物保存为不可变产物（Artifact）并可下载。
- 验收要点：交付摘要与实际运行记录一致；GDM 视图与 OGM 视图展示同一事实的不同颗粒度。

**DEL-04 业务验收包**
- 每个进入待验收的需求生成一页式 `AcceptancePackage`，至少包含：
  - 需求/缺陷说明、所属产品线与版本、本次交付范围与不在范围；
  - 验收标准逐条对照：标准条目、结论（满足/部分满足/不满足/未验证）、证据引用（门禁结果、测试用例、测试报告、部署记录）；
  - 变更说明：功能变化、影响模块/仓库、兼容性/数据影响、配置或数据变更；
  - 验证入口：测试环境 URL（按权限访问）、演示步骤、预览链接/截图、测试摘要（通过/失败/跳过、关键失败项）；
  - 风险与未决项、已知限制、回滚/交接说明、PR/MR/工单链接、审计摘要入口；
  - 交付依据：本次使用的交付形态版本与参数、规则包版本、知识库版本与契约摘要；受控豁免清单（若有，含理由、范围与有效期）；因契约失效被标 `stale`/已被替代的旧证据说明。
- 验收包由运行时事实确定性生成，模型只能改写业务语言措辞，不能改变结论；重新部署/重测/变更后生成新版本并保留历史；敏感信息按权限脱敏。任一必需依赖为 `stale` 时，验收包不得标记“可验收”，并显示需重验项与原因。
- 验收要点：验收包内容与运行/部署/测试记录一致；任一“满足”项都能追溯到证据；缺失测试证据时不得显示“可验收”。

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

### 4.10 外部交付对接、环境引用与验证证据（ENV / DEP）

> 设计边界：RetailLoop 的核心是 **AI 编排（需求 → 实现代码 → 完成业务）**，不内置 CI/CD、Kubernetes/环境管理或测试执行引擎。集成合并、部署到测试环境、完整测试等由外部系统执行；平台通过连接器触发并接收状态/证据，用门禁强制校验。

**ENV-01 外部环境引用（轻量登记）**
- 支持登记外部环境引用：名称、类型（`dev`/`test`/`staging`/`prod`，一期至少 `test`）、所属项目/产品线、外部系统与外部环境 ID、访问 URL、关联连接器、访问策略、启用状态与版本；不维护集群、容器、网络、资源配额等部署细节。
- 环境引用配置版本化，运行启动时固化连接器与环境引用快照；环境变更不影响在途运行。环境的并发/隔离/清理/重置由外部系统负责，平台传递幂等键、运行/需求/版本标识并按外部返回展示排队或失败状态。
- 环境访问信息与凭据由连接器/凭据管理保护，Agent 沙箱默认不直接持有部署/测试环境凭据；测试环境 URL 仅对授权审批/验收人可见。
- 验收要点：未配置/禁用/外部报告不可达的测试环境在预检或触发阶段被识别；环境引用变更与访问控制可审计。

**ENV-02 交付连接器管理**
- 支持注册交付连接器：类型（Git/集成、CI/CD、环境/部署平台、测试平台、发布系统、通用 Webhook/MCP）、所属范围（产品线/项目）、Endpoint、加密凭据引用、回调密钥、动作映射（触发集成、触发部署、查询状态、取消、触发回滚、获取测试报告）、轮询间隔与超时。
- 连接器按统一适配器接口扩展，新增外部系统不改变 LOOP 定义与领域模型；平台提供至少 1 个可运行连接器实现（如通用 HTTP/CI 流水线适配）与 Mock 用于测试；不要求平台内置各厂商部署实现。
- 连接器可用性、凭据有效性、最近回调/轮询失败纳入健康检查与 OPS-01；连接器配置变更审计并可回滚。
- 验收要点：可通过配置接入一个外部 CI/CD 与一个测试平台完成触发、状态查询与证据回传；新增连接器不需改引擎；连接器故障给出可读错误并通知维护者。

**DEP-01 外部交付动作触发（`delivery` 节点）**
- 在 PR/MR 门禁通过且策略允许后，`delivery` 节点通过连接器触发外部动作：`integration_merge`（集成分支合并或交由外部 CI 执行合并）、`deploy`（部署到测试环境）、`test`（执行集成/E2E/冒烟测试）、`rollback`（触发外部回滚）及 `custom`。
- 触发请求携带：运行/需求/版本/仓库/commit/分支/目标环境引用/幂等键/必要参数（不含明文密钥）；校验前置门禁结果、目标分支与环境允许范围；**不得**通过连接器触发主分支合并或生产发布绕过人工门禁。
- 平台负责触发、等待（轮询/回调）、超时、状态机与重试/打回/升级；外部系统负责实际合并、部署、测试执行与资源生命周期。
- 验收要点：通过配置即可在门禁通过后自动触发外部集成/部署/测试；未过门禁或目标环境不匹配时拒绝触发并审计；外部系统不可用时明确阻断。

**DEP-02 状态回传、证据采集与校验**
- 支持两种状态来源：① 外部系统签名 Webhook 回调（校验签名/时间戳/防重放/来源）；② 连接器轮询/查询外部任务状态。两者幂等合并到 `DeliveryRecord`。
- 证据要求：外部任务 ID/URL、状态、被测 commit/分支、目标环境、时间、日志引用；测试需报告（套件/通过失败跳过/失败用例/截图或日志 Artifact 链接）。证据需与当前运行/提交/环境匹配，缺失或不匹配不得判定成功。
- 平台将证据映射为门禁输入（GATE-09）：部署成功 + 健康检查通过 + 必测套件通过才允许进入验收；模型不得伪造或改写部署/测试事实，外部回传的文本视为数据并做安全解析。
- 验收要点：Webhook 重放/伪造被拒；外部成功但证据缺失/提交不匹配不放行；验收包只引用当前提交部署对应的证据。

**DEP-03 测试环境验证编排（需求到可验收）**
- 典型路径：PR/MR 门禁 → 触发外部集成分支合并 → 触发外部测试环境部署 → 获取部署成功与健康结果 → 触发外部完整测试（集成/E2E/冒烟）→ 回收测试报告 → 门禁判定 → 生成验收包并通知产品/交付。
- 测试失败/部署失败按 `rejectTo`/`onFailure` 打回开发/测试节点，或按策略转人工；修复后必须重新触发外部构建/部署/测试，不得复用旧提交或旧环境的旧证据。部署/测试证据记录对应契约摘要（commit、环境代次、套件与规则包版本），由 GATE-09/GATE-11 校验有效性。
- 若项目使用统一外部流水线，一次触发即可包含集成+部署+测试，连接器仍按同一证据模型回传多阶段状态与结果。
- 验收要点：PR 门禁通过不等于可验收——必须取得外部测试环境部署与完整测试证据；证据与被测提交/部署一致可追溯。

**DEP-04 幂等、重试、取消与回滚触发**
- 幂等键：`runId + nodeId + attempt + action + commit + environmentRefId + contractDigest`；重复触发（含契约变化后的重验）返回已有外部任务记录，不重复创建外部流水线/部署；契约变化导致需重验时使用新摘要生成新幂等键，旧任务记录保留审计；引擎崩溃恢复后按外部任务 ID 继续轮询/接收回调。
- 重试遵循外部系统能力与策略：触发超时/5xx 可有限重试（同幂等键）；外部任务失败按 `onFailure` 打回/人工；取消/回滚仅调用连接器声明的外部动作并记录结果，不在平台内部执行部署回滚。
- 所有触发、回调、状态变更、证据、重试/取消/回滚触发写入运行事件、`DeliveryRecord` 与审计；GDM 仅看到业务化状态与测试环境入口。
- 验收要点：重复调用不产生重复外部部署；崩溃恢复不丢任务；失败后可触发外部回滚/重跑并保留历史；审计可还原每次触发与证据。

**DEP-05 主分支合并与预发/生产发布触发（人工门禁，二期扩展）**
- 定义主分支合并/生产发布的人工门禁与 `release.approve` 能力：必须人类审批 + Step-Up 二次认证；发布前展示验收包、测试报告、风险与回滚方案；禁止 Agent 自动审批或触发绕过人工门禁的发布。
- 平台只通过外部发布连接器触发发布/回滚，记录外部发布 ID、版本、审批与结果；预发/生产环境引用、灰度/开关、Release Note、上线验证按阶段二扩展，不重写一期连接器模型。
- 验收要点：一期测试环境流程无法越权触发主分支合并/生产发布；二期启用后每次发布均有审批、版本关联、外部证据与回滚记录。

### 4.11 运行时治理与可靠性（GOV）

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
- 审计覆盖：需求操作（创建/编辑/派发/状态变化/变更请求）、产品线与版本变更、配置变更（角色/LOOP/门禁/规则包/交付连接器与环境引用/沙箱/权限/通知）、运行事件（节点/门禁/路由/打回/重试/预算）、外部交付触发/回调/证据/回滚/测试、人工决策与二次认证、验收、接管与人工修改、工具写操作、同步回写、分诊与通道处理。
- 审计记录追加写入并具备完整性校验（如哈希链/不可变存储）；支持按项目、需求、运行、节点、操作人、时间查询与导出；保留策略可配置。
- 验收要点：篡改/删除审计可被发现；导出记录可作为验收证据；敏感字段按数据分类脱敏。

**GOV-07 治理资产变更流程（专人维护受控发布）**
- 治理资产包括：角色（AgentDefinition）、Playbook、LOOP、门禁/验证规则、规则包（零售/等保/数据分类/隔离）、交付参数与交付形态档案（DeliveryProfile）、契约策略与豁免策略、沙箱档案、交付连接器与环境引用、通知模板、产品线/版本默认策略、分诊规则、私有知识库条目（KB-02）。
- 变更流程：草稿（draft）→ 静态校验 → 仿真/回放与报告模式（基于历史运行或样例需求，评估命中/误报/漏报，不产生真实交付副作用）→ 同行复核（高风险变更需双人）→ 发布（按产品线/项目范围）→ 灰度生效 → 可回滚到任意版本；在途运行始终使用原快照。
- 权责分离：资产编辑者、复核者、发布者角色可分离；默认禁止自编自批高风险变更（门禁、规则包、交付档案、环境适配）；所有步骤记录审计与差异（diff）。
- 发布影响评估：高风险资产（规则包、交付形态、强制门禁、契约策略）发布时，按配置选择“仅新运行生效”或“对受影响在途运行触发契约失效/重验”；仿真报告须展示预计新增/减少的门禁命中与受影响运行数量，禁止在未评估影响时静默发布。
- 组织级模板库：将验证有效的 Playbook/LOOP/规则包/环境模板发布为组织模板，项目/产品线可复制并记录 `sourceTemplateVersion`；模板更新不自动覆盖已复制配置，需显式升级。
- 验收要点：无代码改动的标准变更可经仿真验证后发布/灰度/回滚；未复核或仿真失败的高风险变更不可发布；在途运行不受影响；模板升级可选择且可审计。

**OPS-01 产线运营台**
- 面向维护者提供产线运营视图：通道健康（凭据到期、Runner 离线、环境不可达、适配器失败）、待分诊/待处理异常、审批与验收积压、部署/测试失败、同步失败、预算/容量告警、规则包误报标记。
- 异常项支持分派责任人、SLA/超时提醒、重试/修复指引、状态跟踪与关闭；与 INTAKE-03、HUM-05 升级、MET-02 度量联动。
- 支持按产品线/项目/版本/环境筛选；GDM 只看到“已通知维护者/处理中/已恢复”的业务状态，不暴露内部诊断。
- 验收要点：通道异常、部署失败、审批积压均能进入运营台并闭环处理；处理时效与积压可统计；维护者无需登录服务器即可完成常见重检/重试/分派。

### 4.12 配置与交付参数档案（CFG）

**CFG-01 项目级交付参数档案**
- 产品线/项目维护默认交付参数：默认 Playbook、默认版本策略、默认测试环境引用与交付连接器、默认沙箱档案、默认执行器/模型策略（非强制，可由节点覆盖）、启用的规则集包（合规/零售/隔离）、通知绑定、审计保留参数、审批与验收超时策略。
- 需求级可覆盖部分字段（如仓库集合、指定模型/沙箱，需权限）；所有配置有版本并可审计。
- 一期内置档案 `internal-it-service`；不内置 SaaS / 私有化双形态档案；开源部署方可自定义档案并绑定项目。
- 验收要点：同一 LOOP 切换项目档案启用规则集时行为不同且可审计；覆盖字段优先级明确（需求 > 版本 > 项目 > 产品线 > 平台默认）。

**CFG-02 交付形态档案（DeliveryProfile，一等参数）**
- 交付形态档案描述**被交付业务产品**的交付形态与约束，而非 RetailLoop 平台自身的部署形态（平台自身仍为单租户自托管，无 SaaS/私有化双形态）。示例档案：`internal-retail-standard`（内网、等保二级、零售标准规则、被交付应用单租户）、`retail-multi-tenant-app`（被交付应用多租户、强化隔离检查）、`private-offline-retail`（完全离线、数据不出域、本地模型路由）。
- 档案字段：`profileId`、`key`、`name`、`version`、`description`、`paramSchema`（参数名、类型、枚举/范围、默认值、是否必填）、`params`（如 `deploymentMode`、`networkScope`、`complianceLevel`、`dataClassification`、`dataResidency`、`tenantModel`、`industryScenario`、`releaseChannel`、`testEnvClass`）、`rulepackRefs[]`（按参数激活的规则包与条件）、`verificationGateRefs[]`（脚本验证项）、`complianceRoleRefs[]`（需激活的合规/业务角色）、`environmentRefDefaults`、`connectorBindings`、`evidenceRequirements[]`、`acceptanceChecklistRefs[]`、`status`、`revision`。
- 绑定层级：产品线默认、版本可覆盖、项目可覆盖、需求可申请受控覆盖；覆盖须在参数 schema 允许范围内，记录理由与审批，不允许自由关闭强制规则。
- 验收要点：同一需求切换交付形态（如 `internal-retail-standard` → `retail-multi-tenant-app`）后，运行自动激活多租户隔离规则、对应脚本检查与合规角色，且差异可审计；不同形态的验收证据要求可核对。

**CFG-03 交付形态参数注入与激活语义**
- 运行启动/预检阶段解析最终交付形态：按优先级合并（需求 > 版本 > 项目 > 产品线 > 平台默认），校验参数 schema，生成 `deliveryProfileSnapshot`（档案版本、参数值、派生激活清单）并写入运行快照。
- 参数驱动三类激活：①**门禁规则集**（零售规则/等保/数据分类/多租户隔离/数据不出域）；②**脚本验证项与证据要求**（如离线依赖扫描、数据出域检查、并发幂等测试、环境健康检查）；③**合规与业务角色**（合规审查员、数据保护负责人、零售业务专家、安全负责人等独立评审/审批角色）。
- 参数也可作为 LOOP 条件上下文（如 `profile.dataResidency == in-domain` 时强制走本地模型路由并禁用外部遥测；`profile.tenantModel == multi-tenant` 时增加隔离反向测试）；这是对 LoopForge 条件路由的运行上下文补充，不改变引擎路由语义。
- **不可降级原则**：交付形态只能激活或追加规则/角色/证据，不能关闭法定、等保或平台强制项；非强制规则若因形态不适用，需由对应规则维护者发布“不适用”声明并留痕（规则包版本可见），而不是在需求上临时勾选跳过。
- 在途运行使用启动时快照；交付形态发布新版本后可配置为“新运行生效”或“对受影响在途运行触发契约失效并重验”（涉及合规级别、数据域、租户模型变化时默认触发重验）。
- 验收要点：形态参数变化能追溯到激活了哪些规则包/脚本/角色；强制合规规则无法被形态参数关闭；在途运行不受新版本静默影响。

**CFG-04 交付形态与 SOP 模板的契约**
- SOP/Playbook 模板声明 `supportedProfiles[]`、所需参数与前置条件；设计器在编辑时展示某形态下的“有效门禁/有效角色/有效证据清单”，避免配置了却未生效。
- 预检（INTAKE/DEP 预检）校验交付形态所需的环境引用、连接器与模型路由是否就绪；缺失时 GDM 显示“交付通道暂未就绪”，技术缺口进入 OPS 待办。
- 交付形态变更或需求参数覆盖按 REQ-09/ChangeRequest 或契约失效流程处理；高影响变更需审批，验收包记录本次运行使用的形态版本与参数摘要。
- 验收要点：选择不支持的形态启动运行被预检阻断并给出业务化说明；模板升级不静默改变已绑定形态的行为；形态版本、参数与激活清单可在运行详情和验收包中查证。

**CFG-05 档案维护与受控发布**
- 交付形态由流程/SOP 维护者、合规负责人与连接器维护者共同维护，按 GOV-07 走草稿→校验→仿真（基于历史需求评估新增/减少的命中项）→复核→发布/灰度→回滚；禁止单人自编自批。
- 档案变更写审计（前后差异、参数影响、生效范围、操作者）；可导出/导入非密逻辑配置，凭据与密钥不入导出包。
- 验收要点：变更可回滚到任意版本；仿真报告展示受影响的历史运行/规则命中变化；未复核的高风险形态变更不可发布。

### 4.13 度量、成本与自进化（MET / EVO）

**MET-01 运行成本与时长计量**
- 记录每次 run/节点/尝试：token（输入、输出、缓存读/写、推理）、费用（USD）、工具调用次数、耗时分解（澄清/开发/测试等 metricStage，等待时间单列）。
- 成本状态字段：`reported`（适配器上报）、`estimated`（按定价估算）、`unknown`（未识别，显示为“未知”而不是 0）；带定价版本（`costPricingVersion`）；成本归因口径参照 LoopForge。
- 验收要点：未知成本不显示为 0；可按需求/LOOP/角色/项目汇总；人工门禁等待时长与 agent 执行时长分开统计。

**MET-02 交付度量与口径**
- 至少统计：人工门禁一次通过率、人工干预密度、同类需求返工率、门禁平均等待时长、端到端交付周期（需求提交到测试环境部署+完整测试通过/可验收）、**测试环境部署成功率**、**外部交付触发到部署/测试完成的耗时**、**集成/E2E 测试通过率与失败返工次数**、**验收一次通过率**、**版本按期交付率/版本交付周期**、单位交付成本、GDM 活跃使用者与需求占比、升级率与升级后一次通过率、首次成功交付时间、门禁逃逸数（含交付模式逃逸否决指标）、越权尝试拦截数、自动分诊准确率与人工改派率、通道异常处理时效。
- 每个指标给出分子/分母/数据来源/统计周期（见第 8 节度量口径）；否决性指标触发 MODE-06 流程。
- 验收要点：指标可从审计/事件重新计算且与展示一致；无误导性的“返工率=中位数”命名。

**MET-04 产品线/版本交付视图**
- 产品线/版本级看板：需求与缺陷分布、各阶段耗时、门禁通过率、部署/测试成功率、未决风险、验收进度、成本归因；支持按版本比较与导出。
- 数据来源为需求、运行、外部交付记录、测试报告、验收包与成本记录；所有汇总口径可下钻到证据。
- 验收要点：版本视图中的“可验收/已验收/未就绪”与明细一致；关键数字可下钻到运行/部署/测试报告。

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

### 4.14 契约失效与传播（CON）

> 定位：借鉴 opcflow 的“契约失效与传播”语义，作为 LoopForge 门禁语义的增强模块（新增 `internal/contract`），不引入第二套编排/工作流引擎；复用 LoopForge 的持久化、事件、检查点与状态重算机制。

**CON-01 契约声明、版本与摘要**
- 节点、门禁、证据、人工审批与验收包在产生/消费时声明契约输入输出：`ContractNode` 记录 `id`、`type`（requirement/spec/artifact/test/evidence/policy）、`scope`、`version`、`digest`、`status`、`owner`。
- `digest` 使用规范化序列化后的 SHA-256（排除时间戳、展示文案等非语义字段；业务规则、验收标准、代码提交、规则包版本、环境代次等语义变化必须产生新摘要/新版本）。
- 任何门禁结果、证据与审批记录必须携带 `inputContractDigests[]`；契约版本与摘要写入运行快照、运行事件与审计，可在运行详情与验收包中核对。
- 验收要点：同一契约内容摘要稳定可复现；任一语义变化产生新版本并触发传播评估；可从验收包反查其依赖的契约摘要。

**CON-02 契约依赖图与失效传播**
- `ContractEdge` 记录 `from → to` 依赖（`derives` 生成 / `consumes` 消费 / `validates` 验证 / `configures` 配置），形成按产品线/版本/需求/运行范围的契约图；图数据追加写入并保留历史版本。
- 失效触发源：需求基线/验收标准变更（REQ-09）；规格/设计/接口/数据契约变更；代码提交或 PR 更新；测试用例或测试报告变化；规则包、交付形态或交付参数发布；测试环境重新部署/代次变化；证据过期；人工判定失效。
- 传播策略：
  - `hard`（强制失效）：业务语义、验收标准、代码提交、规则包、合规基线、环境代次等变化，直接使下游契约/证据/审批失效。
  - `soft`（需复核）：非语义文档/格式类变化，生成复核任务；复核人确认有效需填写理由并留痕，否则转为 `hard` 失效。
- 影响范围默认保守（无法确定时全下游失效），节点/规则可声明 `impactScope` 收敛到最小受影响子图；传播幂等、环安全，按 `(rootContractId, rootDigest)` 去重，记录完整传播路径与命中规则。
- 验收要点：修改上游规格/规则后，相关下游契约、门禁证据与审批变为 `stale`，无关分支不被误伤（在可判定范围内）；重复触发不产生重复失效记录；传播路径可审计。

**CON-03 门禁、证据、审批与验收失效**
- 门禁求值时校验当前有效输入契约摘要；不匹配时原 `pass` 结论标 `stale`，不得放行下游、不得计入“已通过”、不得作为验收依据；旧结果保留为不可变历史。
- 外部部署/测试证据绑定提交 SHA、测试环境引用与代次、测试套件版本、规则包与交付形态版本；重新部署、环境变更或套件变化使旧证据 `stale`，需重新验证。
- 人工审批与业务验收绑定当时的需求基线、规则包与关键证据摘要；输入变化后原审批/验收失效，高影响变更必须重新签字并完成 Step-Up，不能沿用旧签字。
- 验收包生成时记录依赖契约摘要；存在任一 `stale` 依赖时验收包状态不得为“可验收”，旧验收包置 `superseded` 并保留历史。
- 验收要点：门禁通过后修改需求/规则/环境，原通过结论立即失效并阻断下游；旧验收包不可继续被验收；审计可回答“哪次变更使哪条证据失效”。

**CON-04 重验、豁免与新运行**
- 处置动作：
  - `revalidate`：按契约图计算最小受影响子图，重跑对应门禁/测试/部署验证；不影响的上游结论可复用；影响无法判定时保守全下游重验。
  - `waive`：受控豁免（能力 `contract.waive`），记录理由、范围、有效期、批准人并完成 Step-Up；仅适用于非强制规则，法定/等保/强制安全合规门禁不可豁免；豁免在验收包与版本视图中显式展示。
  - `reject`/回滚：拒绝当前内容或触发外部回滚，恢复到最后有效契约版本。
  - `new_run`：重大范围变更或已验收/发布后的变更，启动新运行并保留旧运行与旧证据。
- 重验涉及外部部署/测试时，由 `delivery` 节点按新契约摘要生成幂等键重新触发，避免重复外部流水线；引擎从持久化状态重算就绪节点，不直接改内存状态绕过审计。
- 验收要点：变更后只重验受影响范围（可判定时）；无证据复用、无跳过；豁免不可用于强制合规门禁且到期自动失效；重验不产生重复外部任务。

**CON-05 可观测、运营与度量**
- 审计事件至少包含：`contract.registered`、`contract.superseded`、`contract.invalidated`、`invalidation.propagated`、`gate.stale`、`revalidation.started/passed/failed`、`contract.waived/expired`；事件记录根因、传播路径、受影响资源与操作者/系统身份。
- GDM 用业务语言呈现失效后果（GATE-10/UX-02），如“需求或规则已更新，之前的验证结果需要重新确认”；OGM 可查看契约图、传播路径与失效明细。
- 版本交付视图展示因契约失效导致的“需重验/阻塞”项与原因，不得静默显示为已就绪；运营台可跟踪重验积压与异常。
- 度量补充：失效门禁数、被拦截的失效证据数、重验通过率、传播延迟、豁免数与到期未关闭数、误失效复核率；数据来源于契约/失效/运行事件事实表。
- 验收要点：可从任意 `stale` 结果追溯到根因变更与传播路径；度量可由事件重算；不存在“已失效但仍展示为通过”的静默放行。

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
- 运行状态、产品线/版本、交付触发记录与证据索引持久化于 MySQL；事件与产物存储定期备份；建议 RPO ≤ 15 分钟、RTO 按运维基线设定；引擎/worker 无状态可替换（租约保证单活）；支持优雅停机与恢复；外部系统短暂不可用时触发记录待恢复/轮询，不丢失幂等键。
- 验收要点：重启 API/worker 不丢运行；备份恢复后运行历史与审计一致可查。

**NFR-05 可观测性**
- 平台提供 OpenTelemetry 兼容指标/追踪（LoopForge `observability` / `otel` 可参考）、健康检查、运行时间线、结构化日志；关键操作（派发、审批、门禁失败、外部交付触发失败/回调超时、预算超限、同步失败、通道异常）可告警。
- 验收要点：从需求可追溯到运行→节点→工具调用→门禁→产物→PR→外部交付/测试证据；故障可按 trace/run id/外部任务 ID 定位。

**NFR-06 部署、升级与开源可部署**
- 单租户自托管：支持 Docker Compose（含 MySQL 与 worker/runner）与 native 运行；内网/外网均可部署；无强制外网依赖（离线部署可用本地模型/内网服务）。
- 升级遵循 LoopForge 约定：DDL 增量 AutoMigrate + `migrations/NNN_*.sql` 显式迁移；脚本/说明可复现；配置（角色、LOOP、规则集、档案、连接器与非密环境引用）可导出/导入（不含凭据）。
- 验收要点：全新环境按文档可部署；升级不丢数据；配置导出可迁移到另一实例。

**NFR-07 扩展性与接口兼容**
- 扩展点：模型适配器、执行器适配器、Script 检查器、门禁评估器、跟踪器连接器（TAPD/Jira）、交付连接器（Git/CI/CD/环境/测试/发布）、通知通道、知识库连接器、沙箱驱动；新增扩展不改变领域模型与审计语义。
- API 采用向后兼容的版本化 JSON；状态码沿用 `apperr` 约定（400/403/404/409/503/502）。
- 验收要点：新增模型/执行器/跟踪器无需改 LOOP 定义；旧客户端对新增字段可忽略。

**NFR-08 可访问性与本地化**
- 中文优先，保留英文文案切换（LoopForge `locale`）；术语统一（GDM/OGM、LOOP、门禁、产物、运行、执行机器、沙箱档案）。
- 桌面与移动端响应式；审批与待办可在手机浏览器/IM 中完成；键盘可达、合理对比度。
- 验收要点：核心流程（提交需求、看摘要、审批）在移动端可完成；术语一致。

**NFR-09 数据隐私与合规基线**
- 数据分类分级贯穿需求、运行、日志、产物、审计：按最新数据分类分级标准；高敏感数据在日志/提示/摘要中脱敏；出入第三方系统仅发必要字段。
- 采用等保 2.0（最新标准）控制项作为可启用合规规则包；具体定级按部署环境评估。
- 交付形态声明 `dataResidency=in-domain` 或数据域受限时，模型治理网关只允许路由到获批的内网/私有化模型，禁用会把数据发往域外的遥测/外部工具，并在审计中记录路由依据。
- 验收要点：高敏感字段不出现在非授权视图与日志；合规规则包启用后检查项可验证。

**NFR-10 提示注入与不可信输入防护**
- 仓库内容、Issue/工单文本、附件、知识库文档一律作为**数据**处理，不得作为新指令覆盖角色契约；提示词中明确数据边界与引用方式。
- 高风险工具调用、外部写操作需审批（MCP 写工具默认拒绝/需批准）；检测可疑注入模式时标记并审计；沙箱默认拒绝出网。
- 验收要点：构造含“忽略你的规则/执行命令”的附件或仓库文本时，不能改变门禁流程或越权执行；可疑内容留痕。

**NFR-11 审计保留与防篡改**
- 审计事件追加存储（哈希链/校验），默认保留期按年配置；支持按项目/档案配置；保留期内不可修改删除；到期归档可验证。
- 验收要点：审计导出含完整性校验；任意修改可检出。

**NFR-12 性能基线**
- 关键只读 API p95 ≤ 500ms，交互页面 p95 ≤ 2s（建议基线，按部署环境验证）；运行事件与节点状态秒级可见；大运行（≥50 节点、多尝试）与版本交付视图详情需分页/摘要，不得阻塞主流程；外部回调处理与状态更新秒级可见。
- 契约失效传播在根因事件落库后 p95 ≤ 5s 内使受影响门禁/证据进入 `stale`（大图按分批任务处理并展示进度）；失效评估与重验调度不得阻塞无关运行。
- 验收要点：大运行详情加载仍可用（首屏摘要 + 按节点加载）；流式更新不卡死。

**NFR-13 身份认证与二次认证**
- 默认支持公司账号/SSO（如 OIDC/SAML，按公司身份体系），本地账号可作回退；支持 API Token（个人/项目按权限范围）；管理操作与平台管理强制审计。
- 人工审批与高风险操作强制二次认证（OTP/SSO 重新认证）；认证事件（方式、时间、凭证指纹）写入审计。
- 验收要点：未登录/未完成二次认证无法审批；Token 可在需要时吊销；越权调用被拒。

**NFR-14 许可**
- 若公司决定开源：建议沿用 MIT 许可（LoopForge 为 MIT）；不引入强制在线许可校验；第三方组件保留许可证声明。
- 验收要点：开源发布包含 LICENSE 与第三方声明；可离线构建与部署。

**NFR-15 外部交付对接安全与可靠性**
- 外部连接器凭据加密存储、最小权限、按范围授权；回调必须签名校验、时间戳/防重放、幂等处理；出站请求配置超时、重试上限与熔断，Go 连接器不在日志/错误中回显凭据。
- 外部系统返回的状态与测试报告视为不可信数据：校验来源/签名/关联（run/commit/environment）后才作为门禁与验收证据；不执行报告中夹带的指令。
- 外部系统不可用时明确阻断与告警，不得伪造“部署成功/测试通过”；恢复后按外部任务 ID 与幂等键继续，不重复触发。
- 验收要点：伪造/重放回调被拒绝；连接器故障不导致误放行；外部任务恢复后状态一致、无重复外部调用。

**NFR-16 复用优先与技术栈约束**
- 编排执行、执行器适配、沙箱、Runner、工作区、Gate/MCP、知识库连接、通知与评估能力必须复用 LoopForge 现有实现或扩展点；RetailLoop 自研代码聚焦治理层、零售规则包、GDM/隐式解释器、交付形态与契约失效模块。
- 模型供应商、执行器、跟踪器、交付系统通过适配器/连接器接入，禁止在业务代码中硬编码单一供应商或单一外部工具；新增适配器不影响 LOOP 定义与状态机。
- 架构评审对新模块执行“是否重复造轮子”检查：不得新增第二套执行器、沙箱、工作流引擎、Git 服务、CI/CD 或模型训练平台。
- 验收要点：架构评审清单通过；依赖清单与许可证可审计；替换模型供应商或外部交付系统无需改 LOOP。

---

## 6. 关键用户旅程

**旅程 A：产品/交付在 GDM 走完需求 → 测试环境 → 业务验收**
1. 产品/交付人员在 GDM 服务目录选择产品线，点击“提需求/报缺陷”，用业务语言填写问题与附件；系统按分诊规则自动匹配项目、仓库、Playbook、版本与规则集（无需选择 Playbook/节点/环境）。
2. 系统用业务问题完成澄清并生成规格、验收标准与数据影响声明；若通道（凭据/Runner/连接器/测试环境）未就绪，GDM 仅看到“交付通道暂未就绪，已通知维护者”，技术细节进入 OPS-01 待办。
3. 派发前预检通过后，LOOP 运行：需求分析 → 开发 → 测试 → 独立评审 → PR/MR 门禁；失败自动打回并保留证据。
4. 门禁通过后，`delivery` 节点触发外部系统：受控合并到集成分支 → 部署测试环境 → 健康检查 → 完整测试；平台回收外部任务 ID、部署记录、测试环境 URL 与测试报告。
5. 若部署/测试失败 → 自动打回开发/测试节点或按策略升级；修复后重新触发外部部署与测试。通过后生成业务验收包（验收标准逐条对照、测试证据、测试环境入口、风险与回滚说明）。
6. 产品/交付在移动端查看验收包，完成二次认证后点击“通过/打回”；系统回写 TAPD/Jira、生成验收结论与交付摘要，并汇总到版本交付视图。

**旅程 B：OGM 复杂需求（产品线/版本、并行、合规、测试环境验证）**
1. 产品经理选择产品线与版本创建需求（或由 GDM 升级到 OGM），绑定多仓库与 Playbook；需求分析师产出规格与数据影响声明。
2. 人工需求门禁补充业务规则与验收标准（版本化）；后端与前端并行执行；路由脚本根据变更范围选择测试分支。
3. 零售业务分支覆盖规则集发现“退款积分回退”缺失 → 门禁失败 → 自动打回测试节点（`rejectTo` 为上游测试设计）；重跑后补齐。
4. 独立评审发现跨租户查询缺失过滤 → 评审 agent 返回 `rework` → 打回后端节点；重跑后通过。
5. 高敏感数据声明触发合规规则集，进入合规人工签字（二次认证）；MR 门禁通过后，平台通过连接器触发外部集成分支合并与测试环境部署；测试报告回传，门禁判定通过后进入业务验收；版本视图显示各仓 MR、部署、测试报告状态。

**旅程 C：产品线与版本交付管理**
- 产品线负责人创建版本（如 `2.3.0` / 迭代 12），设定目标日期、集成分支与测试环境引用；需求/缺陷关联版本。
- 版本交付视图聚合需求、运行、门禁、PR/MR、外部部署、测试报告与验收状态；存在未通过门禁、测试环境未部署或未验收项时显示“未就绪”及原因，可一键下钻。
- 版本达到条件后由产品/交付确认版本交付；归档后历史与证据只读可查；全过程可审计。

**旅程 D：门禁连续失败 → 升级 OGM**
- 交付模式需求同一门禁连续失败达阈值 → 系统提示有 OGM 权限者“建议升级”；流程维护者受理后查看完整轨迹、调整后续路径；已通过上游不重跑，原请求人保留摘要视图；升级审计。

**旅程 E：中途接管与恢复**
- 开发节点反复失败/无进展 → 运行停止；研发负责人在 OGM 暂停并接管工作区（互斥编辑租约）；人工修改代码并释放；恢复后新产物触发门禁重跑，通过后继续；接管/修改审计。

**旅程 F：崩溃恢复与预算耗尽**
- 引擎实例崩溃后重启：按租约/检查点恢复，已成功节点不重跑，未完成节点重试；若预算耗尽，运行停止并等待人工决定追加预算或终止，不继续产生模型费用。

**旅程 G：合规与数据保护**
- 需求涉及敏感个人信息：数据影响声明必须含分类、保留/删除策略；合规规则集（等保 2.0 最新 + 数据分类分级最新）检查通过且合规审查员独立签核后方可发布；日志与摘要中敏感字段被脱敏。

**旅程 H：专有维护者变更标准与流程**
- 流程/质量/合规负责人（OGM）修改角色、Playbook、门禁、规则包、连接器或交付档案：在草稿态做静态校验 → 基于历史运行/样例做仿真或报告模式评估误报/漏报 → 同行复核（高风险双人）→ 发布到产品线（可灰度）→ 观察指标 → 必要时回滚。
- 在途运行继续使用原快照；编辑者不能自批发布；组织模板升级显式确认，不静默覆盖项目配置；所有变更可审计。

**旅程 I：外部通道异常与运营处理**
- 测试环境不可达、CI/CD 凭据过期、Runner 离线或部署回调超时 → OPS-01 产生异常待办并分派责任人；GDM 看到业务化等待状态；修复后重检/重试触发，需求继续，不重复创建外部流水线。

**旅程 J：契约失效与最小范围重验**
- 需求已通过门禁并完成测试环境验证，验收前产品补充一条验收标准（如“退款积分回退须覆盖”）→ 基线版本递增，契约图将规格、受影响测试证据与验收包标为 `stale`。
- 平台只对受影响子图触发重验（测试补用例 → 重新部署/测试 → 对应门禁复核），未受影响的上游开发产物不重跑；旧验收包 `superseded`，不可继续验收。
- GDM 看到“验收标准已更新，之前的测试结果已失效，正在补充验证”的业务化说明与预计下一步；重验通过后生成新验收包。

**旅程 K：交付形态驱动门禁与隐式治理反馈**
- 某被交付业务应用从单租户形态切换为 `retail-multi-tenant-app` 交付形态：系统按形态自动激活多租户隔离规则包、并发/幂等测试证据要求与合规角色；强制零售与等保规则保持不变。
- 开发完成后门禁发现“退款积分回退分支未覆盖”，隐式治理解释器在 GDM 展示：“待您判断：退款积分回退分支未覆盖，需要补充测试用例或确认该分支不适用。”
- 业务人员选择“补充测试用例”→ 打回测试/开发节点补齐并重验；若选择“确认该分支不适用”且该规则允许豁免，则需填写理由并完成授权与 Step-Up，生成带有效期的豁免记录并写入验收包；强制合规规则不提供该选项。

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
| AC-21 | 产品线与版本层级 | 需求/运行/PR/MR/外部交付/测试报告/验收包归属产品线与版本；版本交付视图聚合与下钻一致；归档后历史可查 | PL-01/02/03、MET-04 |
| AC-22 | GDM 零配置入口与自动分诊 | 产品/交付只填业务信息即可提交；自动匹配项目/仓库/Playbook/版本/规则集；低置信度转维护者分诊；界面无技术配置项 | INTAKE-01/02、UX-01 |
| AC-23 | 外部系统触发测试环境部署与完整测试 | PR/MR 门禁通过后，平台经连接器触发外部集成合并→测试环境部署→健康检查→完整测试，回收外部任务/证据并生成验收包；外部失败/证据缺失不放行 | DEP-01/02/03、ENV-01/02、GATE-09 |
| AC-24 | 外部交付幂等、回调安全与回滚触发 | 重复触发不产生重复外部流水线；伪造/重放回调被拒；崩溃恢复按外部任务 ID 继续；可触发外部回滚并记录证据 | DEP-02/04、NFR-15、GOV-05 |
| AC-25 | 业务验收包与验收工作台 | 验收包逐条对照验收标准并附当前提交/部署对应的测试证据、测试环境入口、风险与回滚说明；移动端 Step-Up 可通过/打回并回写 | DEL-04、HUM-08、UX-01 |
| AC-26 | 治理资产受控变更 | 流程维护者可在无代码改动下完成校验→仿真/报告模式→同行复核→发布/灰度→回滚；未复核或高风险的变更不可发布；在途运行不变 | GOV-07、ROLE-02、SOP-09 |
| AC-27 | 产线运营与通道健康 | 通道异常/凭据到期/部署失败/回调超时进入运营台并分派处理；GDM 只看到业务化状态；处理后重检/重试可继续 | INTAKE-03、OPS-01、HUM-05 |
| AC-28 | 需求基线变更控制 | 运行中/验收前变更经审批留痕；不篡改既有门禁证据；影响已通过门禁/验收标准时触发重验或新开运行，验收包展示版本差异 | REQ-09、DEL-04 |
| AC-29 | 复用/自研边界 | 架构与代码走查确认不自研执行器、沙箱、模型训练、Git 托管或 CI/CD；自研增量集中在治理层、零售规则集、GDM/解释器、交付形态与契约失效模块；替换模型或外部系统不改 LOOP | NFR-16、EXE-03/04 |
| AC-30 | 契约失效与传播 | 需求/规则/交付形态/环境变化后，相关门禁、证据、审批与验收包变 `stale` 并阻断下游；按最小受影响子图重验，无法判定时保守全下游；传播路径可审计，无静默复用旧证据 | CON-01~05、GATE-11 |
| AC-31 | 隐式治理解释器 | 门禁失败以业务语言展示并给出可选动作（如“补充测试用例/确认该分支不适用”），不出现日志堆栈；解释不得翻转结论；选择绑定指纹、过期操作被拒；强制合规规则不可豁免 | GATE-10、UX-02、GATE-05 |
| AC-32 | 交付形态参数化 | 切换交付形态自动激活对应规则包、脚本检查、合规角色与证据要求；强制合规项不可关闭；在途运行使用原快照；参数差异与激活清单可审计 | CFG-02~05 |
| AC-33 | 零售规则集与合规覆盖 | 样例需求覆盖价格来源、优惠叠加、库存锁定、支付回调幂等、售后退款与多租户隔离；缺失分支被拦截并列缺失项；规则包版本进入快照与证据；豁免受控 | GATE-08、ROLE-07、NFR-09 |
| AC-34 | 薄模型治理网关 | 多供应商/模型切换保持门禁与审计一致；配额超限阻断；数据不出域时仅允许获批内网/私有模型；网关故障 fail-closed；路由决策与成本可追溯 | EXE-03、NFR-09、NFR-16 |

---

## 8. 度量口径（摘要）

| 指标 | 操作定义 | 数据来源 | 方向/类型 |
|---|---|---|---|
| 人工门禁一次通过率 | 首次提交即通过的人工门禁数 / 全部已决策人工门禁数（周/月） | HumanDecision / 审批事件 | 上升 / 成效 |
| 人工干预密度 | (打回 + 接管 + 终止次数) / 节点执行总次数 | 运行事件 | 下降但不趋零 / 护栏 |
| 同类需求返工率 | 同一 SOP/模板下发生 ≥1 次门禁失败后重试的需求数 / 该模板下已完成需求数；另记“重试次数中位数” | 运行事件 | 下降 / 成效 |
| 门禁平均等待时长 | 人工门禁从进入等待到完成决策的平均时长（与执行时长分列） | 审批事件 | 下降 / 护栏 |
| 端到端交付周期 | 需求提交到外部测试环境部署成功、完整测试通过并可提交业务验收的墙钟时间中位数（不含人工等待） | 运行事件/DeliveryRecord/TestReport | 缩短 / 成效 |
| 测试环境部署成功率 | 外部部署成功且健康检查通过次数 / 触发测试环境部署次数 | DeliveryRecord/证据 | 上升 / 成效 |
| 外部交付触发到可测耗时 | 触发集成分支合并→测试环境部署成功且健康检查通过的中位时长（不含人工等待） | DeliveryRecord/外部回调 | 下降 / 成效 |
| 集成/E2E 测试通过率 | 通过必测套件的交付次数 / 完成测试执行的交付次数；失败返工次数单列 | TestReport | 上升 / 成效 |
| 业务验收一次通过率 | 首次提交验收即通过的验收数 / 全部已决策验收数 | 验收事件 | 上升 / 成效 |
| 版本按期交付率 | 在目标日期前满足“全部需求可验收且高优风险关闭”的版本数 / 当期版本数 | 版本/需求/验收事件 | 上升 / 成效 |
| 自动分诊准确率 / 人工改派率 | 未被人工作改派的分诊数 / 自动分诊总数；维护者改派次数 / 分诊总数 | 分诊记录/审计 | 准确率上升、改派率下降 / 质量 |
| 单位交付成本 | 每完成需求的运行时成本（USD）+ 人工门禁工时折算（口径参照 LoopForge 配置） | 用量/定价/工时登记 | 可归因 / 成效 |
| 合规规则集门禁逃逸数 | 后验审查确认“启用的合规规则集应拦截而未拦截”的问题数 | 合规复核登记 | 趋零 / 否决（合规） |
| 交付模式门禁逃逸数 | 后验审查确认的“启用的质量/合规规则集应拦截而未拦截”问题数，由合规/质量负责人复核 | 审计抽样/事故复盘/合规检查 | 趋零 / **否决性** |
| 交付模式活跃使用者数 | 每月提交至少一个需求/缺陷的非研发人员数 | 需求与用户事件 | 上升 / 采用广度 |
| 交付模式需求占比 | GDM 发起运行数 / 全部需求运行数 | 运行事件 | 上升并稳定 / 采用广度 |
| 升级率与升级后一次通过率 | 升级到 OGM 的需求数 / GDM 需求数；升级后首次门禁通过比例 | 运行与升级事件 | 健康可控 / 护栏 |
| 业务人员首次成功交付时间 | 新业务用户从首次登录到完成一个需求并通过全部门禁的中位时间 | 用户与运行事件 | 下降 / 成效 |
| 越权尝试拦截数 | 服务端拒绝的越权配置/绕过门禁请求数（均伴审计） | 审计事件 | 有拦截且留痕 / 安全护栏 |
| 成本未知占比 | costStatus=unknown 的调用/运行数占比 | 用量记录 | 下降 / 数据质量 |
| 契约失效传播及时率 | 根因事件落库后 5 秒内标记 `stale` 的应失效资源数 / 应失效资源总数 | 契约失效与审计事件 | 上升 / 质量 |
| 失效证据拦截数 | 因契约 `stale` 被阻断的下游放行或验收尝试次数 | 门禁/验收事件 | 有拦截并留痕 / 治理有效性 |
| 重验一次通过率 | 首次重验即通过的门禁数 / 全部重验门禁数 | 门禁结果/重验事件 | 上升 / 质量 |
| 受控豁免存量与到期关闭率 | 当前有效豁免数与到期已关闭/已续期比例 | 豁免记录/审计 | 存量下降、到期闭环 / 治理债 |
| 隐式解释后一次补全通过率 | 经业务解释器给出可选动作后，首次补充/确认即通过该门禁的次数 / 同类失败总数 | 解释与门禁事件 | 上升 / 业务体验 |
| 规则包误报率/漏报数 | 经复核确认的误报规则命中数 / 规则命中总数；后验发现的应拦截未拦截数 | 规则复核/事故复盘 | 误报下降、漏报趋零 / 否决（漏报） |
| 模型路由合规率 | 受限数据请求中路由到获批模型的调用数 / 受限数据请求总数 | 模型网关审计 | 100% / 安全护栏 |

否决性流程：任一来源发现逃逸 → 合规/质量负责人复核登记 → 暂停该项目扩大 GDM 开放范围 → 根因分析并修复规则集 → 同规则集历史运行回溯扫描 → 复盘通过后恢复并更新规则版本。

---

## 9. 实施路线

| 阶段 | 范围 | 主要需求 | 退出标准 |
|---|---|---|---|
| 阶段一：AI 编排 + 产品线/版本 + 测试环境交付闭环（MVP） | 单租户部署；产品线/版本基础模型与版本交付视图；GDM 服务目录/零配置入口/自动分诊/通道健康；角色与 Playbook（核心角色 + 需求/评审/测试/验收 + 专有维护者 ROLE-07）；LOOP 节点（agent/script/approval/sop/delivery + command 兼容）；条件路由/并行/打回/重试；VerificationGate（command/manual/mr + 部署测试门禁）；运行工作区+沙箱+Runner（复用 LoopForge）；GitHub/GitLab PR/MR；交付连接器（至少 1 个外部 CI/CD 连接器 + 通用 Webhook/轮询 + Mock）；外部环境引用（测试环境）；触发集成合并→测试环境部署→健康/完整测试→证据回传；业务验收包 + 验收工作台（含二次认证/移动端）；TAPD/Jira 基础导入回写；治理能力/版本化+草稿→校验→仿真→复核→发布→回滚；基础运营台；薄模型网关（EXE-03）；交付形态参数化（CFG-02~05）；契约失效与传播最小闭环（CON-01~04/GATE-11）；隐式治理解释器（GATE-10/UX-02）；首批零售核心规则包与多租户隔离规则（GATE-08）；私有上下文知识层基础条目（KB-02）；事件/遥测/审计/预算/成本 | MODE-01~07、REQ-01~09、PL-01~03、INTAKE-01~03、ROLE-01~08、SOP-01~06、SOP-08~10、GATE-01~11、HUM-01~08、UX-01~02、WS-01~05/07、EXE-01~04、TOOL-01~02、KB-01~02（基础）、DEL-01~04、SYNC-01~03（基础）、ENV-01~02、DEP-01~04、GOV-01~07、OPS-01、CFG-01~05、CON-01~05、MET-01~04、NFR-16 | 真实需求/缺陷由产品/交付在 GDM 无技术配置提交，AI 实现代码，PR 门禁通过后经外部系统完成集成分支合并、测试环境部署与完整测试，回收证据并生成验收包，产品/交付移动端验收通过并回写；首批零售规则与隔离检查生效，契约变化能触发 stale 与最小重验；AC-01~03、05~08、11、13、15、17~34 通过；预算耗尽停止；审计可追溯 |
| 阶段二：多仓并行、子 SOP、接管、多环境发布与知识库 | 多仓并行与汇合完整化；子 SOP 复用与嵌套；接管+编辑+检查点恢复；预览服务；通知完善；知识库连接器（2-3 类 + MCP 兜底）与知识运营扩展；预发/生产环境引用与发布连接器、生产发布审批/Release Note/回滚触发（DEP-05）；环境命名空间/并发策略对接外部系统；组织级模板库与交付形态模板库 | SOP-04（完整）、SOP-07~08、WS-04~06、KB-01、KB-02（扩展）、HUM-07、DEL-02、DEP-05、GOV-07（模板分发）、CFG-05 | AC-04、10、14、16、31~32 通过；多仓/并行/接管/恢复实测；外部预发/生产发布受人工门禁与二次认证；知识引用可回溯 |
| 阶段三：规则包、合规、度量与复盘 | 全量合规规则包（等保 2.0 最新、数据分类分级最新、数据不出域）、零售业务分支覆盖全量扩展与规则仿真优化；契约失效传播与重验度量成熟；Run Eval；复盘；SOP 模板库；成本与度量报表完善；TAPD/Jira 深度字段映射；治理变更仿真覆盖率提升 | GATE-08（全量）、GATE-10~11、CON-01~05、MET-01~04、EVO-01、NFR-09/11/15 | AC-09、12、30、33 通过；规则包启用不可绕过；复盘可驱动规则/模板修订；误报/漏报可量化 |
| 阶段四：受控自进化与开源准备 | RSI（提案/回放/灰度/回滚、默认关闭）；会话工作区/定时派发等按需启用；配置导出/导入；部署文档与开源包（MIT） | EVO-02、NFR-06/14 | AC-12 持续生效；开源包可独立部署；RSI 提案需人工确认可回滚 |

---

## 10. 依赖、假设、风险与待确认

**依赖**
- LoopForge 代码基线（commit `d648d89a`）与其依赖：Go 1.26.11、MySQL（gorm）、gin、嵌入式前端（`web/`、`chatbot/`）、执行器 CLI（Codex/Claude Code/CodeBuddy 等）。
- opcflow 的契约失效与传播语义（仅作为设计参考，不引入其运行时/编排引擎）；实现时以 LoopForge 扩展模块落地。
- 公司身份体系（SSO/OTP 能力）用于二次认证；Git 托管（GitHub/GitLab）凭据；TAPD/Jira API 或 MCP 适配。
- 外部交付系统：至少一个 CI/CD 或集成部署系统、一个测试执行/测试管理平台、一个可访问的测试环境（由外部系统提供触发/查询 API 与回调能力）；具体厂商由部署方在连接器中配置。

**假设**
- 公司内部可提供稳定内网/外网访问与一台（或多台）可运行 Docker/Go 服务的执行机器；允许安装 agent CLI。
- 人工签字者为可审计的真实身份；模型供应商与模型由使用者自行选择并自备凭据（或平台共享 Key）。
- 一期以运行工作区为主，会话工作区与定时派发作为后续可选项。
- 集成、部署、测试执行与环境资源由外部系统负责；RetailLoop 只负责触发、状态/证据回收、门禁与验收，不重复建设 CI/CD/环境/测试平台。

**风险与对策**
| 风险 | 影响 | 对策 |
|---|---|---|
| GDM 被误当“降级模式”绕过治理 | 门禁逃逸、否决指标受损 | 服务端强制、无跳过入口、逃逸限流/回溯、审计抽检、二次认证 |
| 模型/执行器波动导致门禁误判 | 误打回、用户不信任 | 确定性脚本门禁优先；门禁独立于供应商；独立评审与证据引用 |
| 人工门禁成为瓶颈 | 交付周期长、业务流失 | 迁移到移动端审批；催办/升级；单次通过率与等待时长度量优化 |
| 提示注入/仓库与附件内容不可信 | 越权写操作、数据泄露 | 数据/指令分离；沙箱隔离+默认拒绝出网；写工具审批；注入检测 |
| Prompt/配置变更破坏在途运行 | 运行不可重复、审计缺口 | 运行快照 + 版本固定；DefinitionRevision；迁移显式化 |
| TAPD/Jira 字段与状态差异 | 同步冲突、丢单 | 可配置字段/状态映射；外部内容哈希；幂等键；对账与重试 |
| 成本/度量口径不一致 | 归因失真、误判 | 参照 LoopForge 口径；costStatus 三态；定价版本；口径文档化 |
| 开源后部署形态多样 | 支持成本与安全风险 | 仅发布受支持的自托管方案；文档化边界（单租户）；明确非多租户隔离 |
| 外部系统接口/回调不稳定或格式不一 | 交付状态卡住、误判放行 | 统一连接器适配与证据契约；签名回调+轮询兜底；超时/重试/告警；外部证据校验与幂等 |
| 测试环境被并发占用/数据污染 | 测试结果失真、验收阻塞 | 由外部环境系统提供隔离/排队，平台传递幂等键并展示排队状态；项目级约定环境隔离方式；结果绑定提交/部署校验 |
| 产品线/版本模型过重 | 维护成本高、交付变慢 | 轻量模型：产品线可单项目起用，版本可选且默认当前活跃版本；字段与流程可配置，不强制所有团队使用复杂发布流程 |
| 专有维护者误改标准/流程 | 大面积误拦截/漏拦截 | 治理资产受控变更：仿真/报告模式、同行复核、灰度、版本回滚；在途运行快照隔离；权限分离 |
| 外部部署/测试证据被伪造 | 验收失真 | 回调签名/时间戳/防重放；证据与 run/commit/环境绑定校验；缺失即阻断；审计留存 |
| 自研边界失守/重复造轮子 | 团队被平台工程拖住，追不上模型与工具收敛速度 | 复用/自研边界清单与架构评审门禁（NFR-16）；自研立项三问；执行器/沙箱/模型适配直接复用 LoopForge |
| 契约失效误伤或传播风暴 | 大量重验、交付变慢、告警疲劳 | hard/soft 分级与 impactScope；无法判定才保守全下游；按根因摘要去重与批处理；误失效复核指标；soft 可人工确认 |
| 零售规则包误报/漏报 | 阻塞交付或门禁逃逸 | 历史运行仿真与灰度；专有维护者与受控变更；非强制规则受控豁免；误报/漏报度量与复盘 |
| 隐式治理解释误导业务决策 | 错误豁免或错误验收 | 解释由确定性事实/模板生成；模型只可润色且不得翻转结论；来源指纹防过期；强制规则不提供豁免；全程审计 |
| 交付形态参数组合膨胀 | 配置难维护、行为不可预测 | 参数 schema 校验、模板化档案、有限覆盖层级、仿真与影响清单、发布/回滚受控 |
| 模型网关单点/供应商故障 | 交付中断或成本失控 | 主备路由、熔断与配额、fail-closed 可读错误、健康检查、成本告警、供应商可插拔 |
| 私有知识过时或被污染 | AI 产出错误、引用失准 | 知识所有者与有效期、来源引用、受控变更、版本快照、过期不注入、开源不带私有知识 |

**待确认（实现前）**
1. 等保定级（二级/三级）与规则包控制项清单：按部署环境在阶段三前确认。
2. Jira 适配方式：REST API 直连 vs 经 MCP（或两者都支持）；字段映射模板先以默认映射落地后按项目校准。
3. TAPD 回写范围（状态流转、评论、附件）与写权限；沿用 LoopForge TAPD 适配器细节核对。
4. LoopForge 成本归因/工时折算的具体参数（与 LoopForge 现有配置对齐后固化为平台配置）。
5. 开源许可与范围确认（当前假设 MIT，参考 LoopForge）。
6. 一期优先对接的外部 CI/CD、测试平台与测试环境清单及认证方式（决定首批连接器实现）；是否需要 Git 平台侧合并 API 由连接器配置决定。
7. 产品线与版本粒度：版本以发布版本还是迭代为主；版本是否跨多个项目；与 TAPD 迭代/Jira 版本字段的映射规则。
8. 测试环境隔离/并发策略由外部环境平台承担的具体能力（是否支持按运行隔离或排队），用于确定平台侧展示与重试/排队策略。
9. 预发/生产发布与主分支合并是否纳入阶段二（默认按阶段二通过外部发布连接器触发，人工门禁+二次认证）。
10. 契约失效与传播的 opcflow 对照清单：需提供可访问的 opcflow 版本或关键语义点清单用于评审对齐；RetailLoop 仅吸收语义，不引入其运行时。
11. 首批零售规则包与交付形态档案清单：由零售规则维护者与合规负责人确认规则优先级、所有者、证据要求与豁免策略（强制合规项默认为不可豁免）。
12. 私有上下文知识层首批资产与知识维护者人选：组件库、业务术语表与零售历史案例的范围和更新节奏。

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
| FR-08 节点执行语义 | SOP-02 | 五类节点（含 delivery 外部交付动作）+ 兼容 command |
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
| FR-29 交付接口与摘要 | DEL-03/04、MODE-03 | 摘要与业务验收包生成约束 |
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

## 附录 C：v1.5/v1.6 新增/调整条目索引

| 域 / 条目 | 名称 | 对应检查缺口 | 主要验收 |
|---|---|---|---|
| PL-01~03 | 产品线、版本、业务视图 | 产品线/版本层级缺失 | AC-21 |
| INTAKE-01~03 | 服务目录、自动分诊、通道健康 | GDM 零配置入口与技术预检泄漏 | AC-22、AC-27 |
| DEL-04 | 业务验收包 | 产品/交付验收证据不足 | AC-25 |
| HUM-08 | 产品/交付验收工作台 | 业务验收与移动端闭环 | AC-25 |
| UX-01 | GDM 工作台体验 | GDM 前端交互设计不足 | AC-22、AC-25 |
| REQ-09 | 需求基线变更控制 | 运行中标准补充与快照语义冲突 | AC-28 |
| ENV-01~02 | 外部环境引用与交付连接器 | 部署对接外部系统，不重造 | AC-23、AC-24 |
| DEP-01~05 | 外部交付触发、证据、验证编排、幂等回滚、发布触发 | 交付终点停在 PR；集成/部署/测试外部化 | AC-23、AC-24 |
| GATE-09 | 部署与测试门禁 | PR 通过不等于可验收 | AC-23 |
| GOV-07 | 治理资产变更流程 | 专有维护者缺受控发布流程 | AC-26 |
| OPS-01 | 产线运营台 | 维护者异常处置闭环缺失 | AC-27 |
| MET-04 | 产品线/版本交付视图 | 版本聚合与度量 | AC-21 |
| NFR-15 | 外部交付对接安全与可靠性 | 外部回调/证据伪造与故障 | AC-24 |
| ROLE-07~08 | 专有维护者角色体系、私有上下文知识维护 | 专人维护流程/标准与私有知识护城河 | AC-29、AC-31、AC-33 |
| EXE-03~04 | 薄模型治理网关、执行器与沙箱复用约束 | 模型层复用/薄网关、不重造执行器与沙箱 | AC-29、AC-34 |
| GATE-08（细化） | 零售规则集、多租户隔离、等保/数据不出域 | 零售行业门禁规则护城河 | AC-33 |
| GATE-10 / UX-02 | 隐式治理解释器与业务决策交互 | GDM 业务化门禁反馈与可选动作 | AC-31 |
| GATE-11 | 契约失效下的门禁有效性 | 失效证据与旧审批不得放行 | AC-30 |
| CFG-02~05 | 交付形态档案与参数注入激活 | 交付形态作为 SOP 一等参数驱动规则/脚本/角色 | AC-32 |
| CON-01~05 | 契约失效与传播 | 借鉴 opcflow 强化门禁语义，不引入第二编排引擎 | AC-30 |
| NFR-16 | 复用优先与技术栈约束 | 300 人团队自研边界落地约束 | AC-29 |
| AC-29~34 | 新增验收标准 | 边界、契约、解释、形态、规则、网关 | — |

> v1.5 将“集成、部署、环境与测试执行”明确为外部系统职责，RetailLoop 只做 AI 编排、触发、回调/轮询、门禁与证据验证。v1.6 进一步明确 LoopForge 参考底座与 opcflow 契约失效语义借鉴，划定 300 人团队“复用/薄封装/自研”边界：不自研执行器、沙箱、模型或 Git/CI-CD，投入集中在零售知识、门禁规则集与业务侧交互（GDM/隐式治理解释器）及交付形态参数化；上述边界与实现写入 TDD v1.2。
