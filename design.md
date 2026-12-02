**检测覆盖的 6 类攻击大类**（报告分组权威口径：`aihub_skill_audit/data/taxonomy/threat_groups.yaml`，6 大检测类 × 17 类检测范围，对齐 Cisco AI Security and Safety Taxonomy 的 ThreatCategory）：

| # | 攻击大类 | 覆盖的检测范围 |
|---|---|---|
| 1 | 注入与执行 | 提示注入、命令注入 |
| 2 | 数据与密钥 | 数据外泄、硬编码密钥 |
| 3 | 隐藏与伪装 | 混淆、Unicode 隐写、恶意软件 |
| 4 | 滥用与越权 | 未授权工具使用、工具链滥用、自主性滥用、资源滥用 |
| 5 | 信任与供应链 | Skill 发现滥用、传递信任滥用、供应链攻击 |
| 6 | 策略与内容 | 策略违规、有害内容、社会工程 |

**需求描述**（按 5W2H 方法）：

| 维度 | 内容 |
|---|---|
| **What（做什么）** | 在 Skill 资产发布流程中构建系统自动化安全扫描能力：**自动识别、分析和拦截存在安全风险的 Skill 资产，生成结构化安全评估报告**，为运营审核提供依据，并向资产发布者开放报告查看和下载能力 |
| **Why（为什么）** | Skill 本质由 SKILL.md 描述文件及脚本、配置、资源文件组成，可能包含恶意指令与提示词注入、敏感信息泄露、恶意代码与危险命令、不安全的外部资源引用四类问题；攻击手段隐蔽，仅依赖人工审核量大、标准不一且易漏检 |
| **Who（谁）** | 资产提供者（被扫描/被拦截方，可查看完整报告）、资产使用者（查看已上架资产报告，仅两档结论）、运营审核人员（消费扫描结论做最终发布裁决）、安全检测服务（执行方）、AIHub 平台服务（编排与透出方） |
| **When（何时）** | 作者提交发布申请或新增版本时**自动触发**（仅更新基础信息不触发）；运营复审时回写审核结论（仅审计）；资产上架后使用者随时查看 |
| **Where（何处）** | 触发点在 AI资产平台发布流程（用户面）；扫描执行在安全检测服务（纯内部机机面，仅平台服务调用）；报告透出经平台服务渲染；交付局点：中国站 |
| **How（怎么做）** | 三级递进：L1 确定性静态扫描（七引擎 + triage 三态分诊）→ L2 LLM 语义深检（三遍共识 + 中位判决）→ 人工审核兜底；严重/高危自动驳回，中低危转人工；结构化 JSON 报告存库、经平台透传前端渲染 |
| **How much（做到什么程度）** | 覆盖四类风险、六大检测类 × 17 类检测范围、163 条规则；评分 0–100 扣分制；L2 fail-closed（判官故障不放行）；扫描失败重试 1 次后转人工兜底，**不自动放行、不无限阻塞** |


## 2 整体方案设计（必填项）

### 2.1 方案总体思路

采用「**确定性静态扫描（L1）+ LLM 语义深检（L2）+ 人工审核**」三级递进：

- **L1 负责确定性问题**：七引擎覆盖四类风险（恶意指令/提示词注入、敏感信息泄露、恶意代码/危险命令、不安全外部资源引用）的可静态判定形态，结论确定性、可复现、可审计；
- **L2 负责语义级问题**：对 L1 未拦截（AUTO_PASS / PENDING_REVIEW）的资产做提示词注入、隐蔽指令等语义深检；三遍共识 + 中位判决保证稳定性；fail-closed 保证外部服务故障不放大风险；quiet 门控（AUTO_BLOCK 不进 L2）节省约 58% 判官调用量；
- **人工审核兜底**：运营人员综合风控审核结果、扫描结论与详细报告做最终发布决策；误报与新攻击样本经**检测服务内部运营流程**回流规则库（规则包版本化承载），形成检测能力闭环。

**系统边界（本方案核心修订）**：

**端到端时序图**（三方交互，阶段编号与 3.1.2 一致）：

![Skill 安全检测端到端时序图](../ScreenShot_20261124105159.PNG)

> 时序图沿用检测内核实测时序基线（`AIHubSkillAudit/ScreenShot_20261124105159.PNG`）。对照 v3 口径有两处差异：① 平台→检测服务的提交为 **OBS 包引用**（非 multipart 包上传），检测服务自行拉取；② 扫描完成后**平台不轮询**，由作者刷新页面触发 lazy read-through（见 3.1.2 阶段四）。如图形与本节文字有出入，以文字口径为准。

### 2.2 三方职责矩阵

| 方 | 实现内容 | 不做什么 |
|---|---|---|
| **前端（用户端+运营端）** | 只调 AIHub 平台服务，**不直连检测服务**。用户端·作者：发布流程「安全扫描中」状态展示、刷新触发状态更新、版本历史报告查看/导出、驳回原因与完整报告展示；用户端·使用者：版本历史报告查看、两档安全结论展示、免责声明渲染；运营端：待扫描页签（只读）、可审核列表、风控+扫描+报告综合视图、复审操作、资产版本文件下载 | 不做任何扫描业务逻辑、不感知 triage 三态与 L1/L2 内部口径 |
| **AIHub 平台服务（AIHubService）** | 发布流程编排与 apply_status/product_status 状态机衔接（INIT→WAIT_CHECK→WAIT_APPROVE/APPROVED/REJECTED）；发布/新增版本节点内部调检测服务「提交扫描」（传 OBS 包引用）；结论分流：AUTO_BLOCK→系统驳回（原因「安全检测不通过」）；作者刷新时 lazy read-through 查询检测服务并回写自有表；安全检测状态透出（产品四态口径，含评分）；安全标识置位（发布成功事务内，不调检测服务）；商用/跨云同步限制（疑似/高风险资产）；报告 JSON 透传给前端；运营复审业务动作（内部调检测服务回写接口）；特性开关与降级编排（扫描 FAILED 自动重试 1 次、仍败转人工兜底+告警） | 不解析、不修改扫描结论与报告内容（只读透传）；不复制报告明细；不管理扫描任务执行 |
| **安全检测服务（scan_service）** | **纯内部机机服务**，仅平台服务调用。接收扫描任务（OBS 包引用，非 multipart）；异步执行 L1/L2（子进程调 CLI，带超时）；自有库落扫描记录与结构化报告 JSON；进度/结果/报告查询接口；审核结论回写接口（仅记录，不反作用）；原始 JSON 报告预存 OBS（增量检测数据预留）；baseline 防篡改巡检（内部）；健康度评分模型计算；抑制项与规则治理（内部运营流程，规则包版本化） | 不对外暴露任何面（不入 aihub-openapi-* / aihub-web-manager）；不受人工审核结论影响扫描行为；不懂 apply_status 等平台业务状态机 |

### 2.3 技术选型

| 项 | 选型 | 说明 |
|---|---|---|
| 检测核心 | `aihub-skill-audit` CLI（Python） | 已实现，七引擎 + L2 + baseline，退出码 0/1/2/3 语义门禁 |
| 检测服务框架 | FastAPI + 子进程执行器 | 已有骨架；本期异步化改造 + 落库 + 报告表 |
| 包与报告存储 | 平台 OBS | Skill 包经 `POST /repos/signature` 既有范式入库；检测服务持临时凭据拉取；原始 JSON 报告预存 |
| 数据库 | MySQL（检测服务私有库） | 扫描记录表 + 报告表；不与平台共库 |
| 完成通知 | **无回调、无 MQ** | 检测服务只更新自有表状态位；作者刷新页面触发平台 lazy read-through；游客面只读已定格状态。模版「消息队列数据结构」一节不涉及 |
| 机机认证 | 遵循现有内部认证基线 | 内网隔离 + 服务间认证；方案只声明边界，不发明新机制 |

### 2.4 约束/依赖

1. 产品规则②笔误口径（见 1.1）：严重/高危直接驳回、中低危人工审核；
2. 新增/变更接口须经架构 Sub-TMG 评审（《OpenAPI评审模板.xlsx》）；
3. 检测服务需申请 AIHUB 微服务编码（错误码 `AIHUB.XXXXYYYY` 的 XXXX，AIHubService=0001 已占用）；
4. L2 依赖内部 LLM 判官服务配额（并发约 10 任务上限的依据）；
5. 特性开关本期仅 item_type=skills 生效，可灰度放量。

---

## 3 功能设计（必填项）

### 3.1 业务流程设计

#### 3.1.1 业务用例

| 用例 | 参与者 | 关键结果 |
|---|---|---|
| 提交发布申请触发扫描 | 资产作者 / 平台 / 检测服务 | 申请进入 WAIT_CHECK，扫描任务创建 |
| 查看扫描进度（作者） | 资产作者 / 平台 / 检测服务 | 作者刷新页面 → 平台查检测服务 → 回写自有表 → 展示最新状态 |
| 扫描结论分流 | 平台 | AUTO_BLOCK→驳回+完整报告；AUTO_PASS/PENDING_REVIEW→WAIT_APPROVE 人工审核 |
| 审核发布 | 运营人员 / 平台 | 通过→上架+安全标识；不通过→驳回 |
| 查看安全评估报告（使用者） | 资产使用者 / 平台 | 版本历史报告 + 两档总体结论 |

#### 3.1.2 首次发布流程（场景 S1）

**阶段一｜提交与任务创建（安全检测状态：扫描中）**

1. 作者完成 Skill 创建及信息配置后提交发布申请（初始版本 V1.0.0 完整包，已按 `repos/signature` 范式存入平台 OBS 仓库）；
2. 平台服务内部调检测服务 `POST /scans`，携带 **OBS 包引用**（item_type=skills / item_id / item_name / item_version / 包对象引用），检测服务自行拉取——不做 multipart 二次上传；
3. 检测服务生成 UUID 主键，写扫描记录初始行（scan_progress=CHECKING），**返回 202 + 任务 ID**，异步调度 `run_scan_task`；
4. 平台 apply_status: INIT→WAIT_CHECK（资产状态「审核中」，版本历史初始版本同步「审核中」，增加安全检测状态：**扫描中**）。

**阶段二｜L1 确定性静态扫描**

5. 任务执行器以子进程调用 CLI `aihub-skill-audit scan`（带超时保护，`TimeoutExpired → TIMEOUT`）；
6. CLI 执行 L1 七步流水：装载（三输入源独立哈希）→ 七引擎顺序扫描 → 归一化 → 策略过滤 → CEL 门控 → triage 三态分诊 → 报告产出；退出码承载硬结论（0 放行 / 1 拦截 / 2 输入错误 / 3 内部错误）。

**阶段三｜L2 语义深检（quiet 门控后）**

7. AUTO_BLOCK（CRITICAL/HIGH 或 enforce 门控拒绝）→ **跳过 L2**（quiet 门控，省约 58% 判官调用量）；
8. AUTO_PASS / PENDING_REVIEW → L2 语义深检（三遍共识 + 中位判决 + VerdictCache 判重 + 只升不降 + fail-closed 回落 L1）；
9. L2 新发现经 `override_severity → normalize → apply_findings` 并入 L1 findings 重新 triage。

**阶段四｜结果落库（检测服务侧，无回调）**

10. 任务执行器回传 `ScanTaskResult`，检测服务一次性回填自有表：scan_progress=DONE + scan_status / scan_decision / risk_counts / 评分 / 报告（结构化 JSON 存报告表 + 原始 JSON 落 OBS 预存）；
11. **平台不轮询**。作者刷新资产详情/版本历史页 → 平台服务调检测服务 `GET /scans/{id}` → 检测到 DONE 时回写自有 item/version 表（安全检测状态 + 评分 + report_id 引用）并返回最新状态。

**阶段五｜结论分流与发布裁决（平台侧）**

12. 平台按结论分流（lazy 同步或运营打开工作台时触发同一同步逻辑）：
    - **AUTO_BLOCK** → 系统直接驳回（apply_status=REJECTED，驳回原因「安全检测不通过」），向作者展示**完整安全评估报告（含高危明细+修复建议，作者可见）**，作者修改后重新提交（平台自动版本 +1，回到阶段一）；
    - **AUTO_PASS / PENDING_REVIEW** → apply_status=WAIT_APPROVE，进入运营可审核列表；
13. 运营人员综合风控审核结果、扫描结论及完整报告（含威胁明细）做最终决策：通过→资产发布成功（ONSHELF，安全标识置位）；不通过→驳回并向作者反馈原因；
14. 运营复审动作触发平台内部调检测服务 `POST /scans/{id}/audit-conclusions` **回写审核结论（仅记录，不反作用）**，供安全运营离线做误报分析；
15. 发布成功的版本进入 baseline 归档（目标/规则包/策略三重哈希绑定），供防篡改巡检。

**失败与降级路径**：提交/执行失败（超时/输入错误/内部错误）→ 平台自动重试 1 次（间隔退避）→ 仍失败则 scan_status=FAILED、无结论（scan_decision=NULL、risk_counts={}），**转人工审核兜底 + 告警**，作者无感，不自动放行也不无限阻塞（fail-safe-to-human；L2 内部另有 fail-closed 回落 L1）。

#### 3.1.3 更新资产流程（场景 S2）

| 场景 | 处理规则 |
|---|---|
| 仅更新基础信息（介绍、名称、描述等） | 只执行风控审核 + 人工审核，**不触发安全扫描** |
| 新增版本 | 新版本完整包扫描（风控审核 + 自动化安全扫描） |
| 被驳回后修改重新提交 | 平台**自动版本 +1**，每版本一条独立扫描任务、完整包重扫（增量扫描为后续框架演进，本期仅 OBS 原始 JSON 数据预留） |
| 版本维度 | 每版本独立扫描任务与报告；作者可查历史版本扫描结果及报告（`GET /scans?item_id&item_version` 分页） |

#### 3.1.4 使用者查看报告流程（场景 S3）

使用者访问已上架资产的版本历史 → 读**平台自有表已定格状态**（可见资产均已发布成功，无需实时查检测服务）→ 总体结论只透出两档：①未检测出风险 ②检测到疑似风险（高风险资产发布直接失败，使用者不可见）；疑似风险资产若运营审核通过，按**原始安全检测报告**呈现（不美化、不隐藏）。

#### 3.1.5 运营审核流程（场景 S4）

1. 工作台分两个页签：**待扫描**（WAIT_CHECK，只读，展示扫描中状态）与**可审核**（WAIT_APPROVE，扫描完成才进入，风控+扫描+报告三材料齐备）；
2. 审核视图综合展示：风控审核结果、扫描结论（全量三态口径）、风险分布（六大类概览）、完整报告（结构化 JSON 渲染）；
3. 支持在线查看报告与资产版本文件下载（平台既有能力）；
4. 复审动作 → 平台调检测服务审核结论回写接口（记录 CONFIRM_RISK / PASS + 审核人 + 时间）。


### 3.2 子系统/模块设计

#### 3.2.1 前端设计

| 模块 | 实现内容 |
|---|---|
| 用户端·发布流程 | 提交后展示「安全扫描中」提示；刷新页面触发状态更新（平台 lazy read-through）；被驳回时展示驳回原因「安全检测不通过」+ 完整报告入口（作者可见高危明细与修复建议） |
| 用户端·版本历史 | 每版本安全检测状态（四态中作者侧三态：扫描中/未检测出风险/检测到疑似风险——高风险态在驳回上下文呈现）、报告查看入口 |
| 用户端·报告页 | 渲染检测服务结构化报告 JSON（Skill 基础信息/总体摘要/评分与风险等级/风险数量统计/威胁捕获概览/威胁明细/免责声明）；「下载报告」= 前端本地导出（服务端无文件下载接口）；使用者侧结论过滤为两档 |
| 运营端·审核工作台 | 待扫描/可审核双页签；风控+扫描+报告综合视图；复审操作（通过/驳回+理由）；资产版本文件下载 |
| 呈现规范 | 免责声明文案固定：「本报告由 AI 生成，仅供您参考，华为云不对此报告的准确性、完整性等进行任何担保或承诺，请您谨慎考虑是否使用」 |

#### 3.2.2 AIHub 平台服务（AIHubService）设计

**实现功能设计**：

| 功能 | 说明 |
|---|---|
| 扫描触发 | 发布/新增版本节点内部调检测服务 `POST /scans`（OBS 包引用）；特性开关（本期 item_type=skills）先行判断 |
| 结论分流 | AUTO_BLOCK→REJECTED（驳回原因「安全检测不通过」）；AUTO_PASS/PENDING_REVIEW→WAIT_APPROVE |
| 状态 lazy 同步 | 作者刷新/运营打开工作台时调 `GET /scans/{id}`，检测到 DONE 回写自有表（安全检测状态+评分+report_id 引用）；**只读检测服务数据，不修改** |
| 报告透传 | 前端→平台→检测服务 `GET /scans/{id}/report`，平台不解析不缓存报告明细 |
| 安全标识 | 自有字段，任一安全已发布版本→详情页（资产名称旁）展示；发布成功事务内置位，不调检测服务 |
| 商用限制 | 疑似/高风险资产不允许商用、不支持同步其他云平台（发布后置条件） |
| 失败处理 | FAILED 自动重试 1 次（退避）→ 仍败转人工兜底 + 告警 |
| 复审联动 | 复审动作内部调检测服务审核结论回写接口 |

**数据库设计**（平台自有库，增量）：

| 表 | 变更 |
|---|---|
| item / item_version | 新增透出字段：`security_scan_status`（产品四态口径值）、`security_score`、`report_id`（引用检测服务报告）；item 增加 `safety_flag` 安全标识 |

**对外接口（面向前端）**：既有 item 详情/列表接口**响应体增加属性**（符合 API 规范兼容性要求）；报告查看走平台代理透传；管理面新增复审动作接口（action 建议 `aihub:item:reviewSkillScan`，读写分离，读写 Action 独立）。

#### 3.2.3 安全检测服务（scan_service）设计

**功能总览**：

| 功能 | 说明 |
|---|---|
| 扫描任务 | `POST /scans` 接 OBS 包引用（临时凭据拉取），202 + 任务 ID；生成 UUID 主键，写扫描记录初始行；异步执行 |
| 检测执行 | 子进程调 CLI（zip 安全解包 `_assert_safe_entry` + 超时保护）；L1 七步流水 + quiet 门控后 L2 深检（内部策略 `llm_semantic` 默认开，**不暴露给平台/前端**） |
| 评分模型 | 满分 100，CRITICAL −40 / HIGH −25 / MEDIUM −10 / LOW −3 / INFO 不扣，下限 0；风险等级绑定 decision 不由评分反推 |
| 报告产出 | 结构化 JSON 报告存报告表（摘要字段+明细拆分，LONGTEXT+压缩）；原始 JSON 同步落 OBS（口径追溯 + 增量检测数据预留）；HTML/markdown 仅 CLI 内部能力，服务面不产出 |
| 状态位 | 只更新自有表（CHECKING→DONE 单向，成功失败均达 DONE，差异由 scan_status/scan_decision 表达）；无回调无 MQ |
| 审核结论回写 | `POST /scans/{id}/audit-conclusions` 仅写审计字段（manual_review + 审核人 + 时间），**不改变 scan_decision、不生成抑制项、不影响规则策略**（回写≠反作用） |
| 误报治理 | 检测服务内部运营流程：安全运营基于回写的审核结论离线分析，确认风险→规则增强候选，误报→抑制项候选；经规则包版本化（YAML+.yara，baseline 绑定规则包哈希）承载 |
| baseline 巡检 | 内部运维能力（`verify-baseline` 身份比对：name/version/target_hash/baseline_id），不对外 |

**A. 实现框架**

FastAPI 单服务 + **子进程执行模型**的分层架构：API 层只做协议适配，全部检测逻辑封装在既有 CLI 内核（`aihub-skill-audit`）中，服务层不重复实现任何检测代码——服务进程与检测进程故障隔离，内核可独立离线演进（规则包/判官策略升级不动服务）。

> **【图占位｜检测服务分层架构图】**（请替换为实际图片引用）
> 路径：`D:\codehub\AI资产\SkillAudit\.diagrams\2026-11-24_skillaudit_layered_arch\out\skillaudit_layered_arch.png`（同目录备 .svg/.drawio）
> **【图占位｜扫描任务生命周期全景图】**（待绘制）
> 路径：`D:\codehub\AI资产\SkillAudit\.diagrams\2026-12-01_skillaudit_scan_task_lifecycle\out\skillaudit_scan_task_lifecycle.png`（同目录备 .svg/.drawio，图源 `src\*.dot`）

| 层 | 组件 | 职责 | 现状 |
|---|---|---|---|
| API 层 | FastAPI 路由（6 个机机接口） | 请求校验、流控（提交 1 TPS/查询 10 QPS）、机机认证、错误码统一封装（AIHUB.XXXXYYYY） | 骨架已有；本期补流控、错误码、落库 |
| 编排层 | TaskManager | 任务接收、幂等检查、扫描记录初始行落库、异步调度 `run_scan_task` | 本期新建 |
| | 并发控制 | 信号量限并发（初值 10，按 L2 判官配额），超出排队不拒单 | 本期新建 |
| | 超时看护 | 任务级超时（TimeoutExpired → TIMEOUT → FAILED） | 本期新建 |
| 执行层 | TaskRunner（子进程执行器） | 子进程调 CLI、采集退出码（0/1/2/3）与结构化输出；单任务崩溃不影响服务进程 | 已有 |
| | 临时工作区 | OBS 拉包 → 安全解包 → 扫描 → 无论成败均清理 | 解包已有；本期补拉包与清理闭环 |
| 内核层 | L1 七引擎 / triage / L2 判官 / 报告器 / baseline | 全部检测逻辑；不感知任务模型与接口形态 | 已实现（163 条规则、六类报告口径） |
| 数据层 | MySQL 私有库 + OBS | 扫描记录表、报告表；包只读拉取、原始 JSON 报告预存 | 本期新建 |

**部署形态**：独立于平台服务部署（容器化、纯内网路由）。横向扩展的硬约束是 **L2 判官配额**——并发上限 10 为服务全局约束（多实例共享配额）；扩容时以扫描记录表行级抢占保证「一任务一执行者」，本期按单实例起步。

**B. 总体方案（任务模型与状态机）**

**任务模型**：

- 一任务 = 一次 (item_type, item_id, item_version) 的**完整包**扫描；UUID 主键（应用侧生成，时间有序）；
- **幂等规则**：同三元组存在 CHECKING 中任务 → 202 返回既有任务 ID（防重复触发）；终态且 scan_status=SUCCESS → 409 重复提交（`AIHUB.XXXX0003`）；终态且 FAILED → **允许新建任务**（承载平台侧重试，见 5.1），旧记录保留为版本扫描历史；
- 结论与报告只在任务完成后一次性产出，CHECKING 阶段无中间结论。

**状态机**（scan_progress 单向流转，无回退态）：

```
CHECKING ───任一终局───► DONE
                          ├─ scan_status=SUCCESS：scan_decision∈{AUTO_PASS, PENDING_REVIEW, AUTO_BLOCK}
                          │                        + risk_counts + security_score + risk_level + report_id
                          └─ scan_status=FAILED  ：scan_decision=NULL、risk_counts={}、security_score=NULL
                                                    （无结论，平台侧转人工审核兜底 + 告警）
```

**错误码段**（XXXX 待微服务编码申请，行动项 §8-13）：

| 场景 | HTTP | error_code |
|---|---|---|
| 参数校验失败（item_type 非法 / OBS 引用缺失） | 400 | AIHUB.XXXX0001 |
| 任务不存在 | 404 | AIHUB.XXXX0002 |
| 重复提交（SUCCESS 终态后同版本再触发） | 409 | AIHUB.XXXX0003 |
| 触发流控（超 TPS/QPS 配额） | 429 | AIHUB.XXXX0004 |
| 服务内部错误 | 500 | AIHUB.XXXX0500 |

**C. 扫描执行各阶段流程**

> 阶段 0–6 与 3.1.2 端到端时序对应；本节为检测服务侧细化。

**阶段 0｜任务接收（接口同步部分，毫秒级）**

1. 校验请求：item_type ∈ ItemType 枚举（`skills`）、OBS 引用（bucket + object_key）完整、item_version 格式合法；
2. 幂等检查（规则见 B）；
3. 写扫描记录初始行：scan_progress=CHECKING，结论类字段全部置空（NULL / `{}`）；
4. 返回 `202 {id, scan_progress:"CHECKING"}`；`run_scan_task` 进入调度队列（信号量满则排队，不阻塞 HTTP 响应）。

**阶段 1｜包拉取与安全解包（执行器，临时工作区）**

5. 持平台传入的临时凭据从平台 OBS 拉取 Skill 包（检测侧**不做包持久化**）；
6. 前置校验：包体量上限、类型白名单（防 zip 炸弹前置拦截）；
7. `_assert_safe_entry` 安全解包：拒绝绝对路径、`..` 路径穿越、超长路径，解包至临时工作区；
8. 失败路径：拉取/校验/解包任一步失败 → 本任务 FAILED（无结论）→ 平台侧重试 1 次为**新任务**（幂等规则放行），仍败转人工兜底+告警；临时工作区无论成败均清理。

**阶段 2｜L1 确定性静态扫描（七步流水）**

> **【图占位｜L1 流水时序图】**（请替换为实际图片引用）
> 路径：`D:\codehub\AI资产\SkillAudit\.diagrams\2026-11-24_skillaudit_l1_flow\out\skillaudit_l1_flow.png`（同目录备 .svg/.drawio）

| 步 | 动作 | 说明 |
|---|---|---|
| 2.1 | 装载 | 三输入源（SKILL.md / 附件 / 清单）独立装载与哈希——后续 baseline 绑定与 VerdictCache 判重的锚点 |
| 2.2 | 七引擎顺序扫描 | static → yara → pipeline → python_ast → bytecode → alignment → correlation，163 条规则（版本化规则包承载） |
| 2.3 | 归一化 normalize | 各引擎差异字段统一为标准 finding（id / 威胁类别 / 严重级 / 证据 / 位置 / 修复建议） |
| 2.4 | 策略过滤 | 抑制项按（规则 ID × 目标指纹）生效，误报豁免不进结论 |
| 2.5 | CEL 门控 | 白名单化 CEL 表达式决定每条 finding 为 enforce（拦截）或 quiet（仅报告） |
| 2.6 | triage 三态分诊 | 任一 CRITICAL/HIGH 或 enforce 拒绝 → AUTO_BLOCK；仅 MEDIUM/LOW → PENDING_REVIEW；无命中 → AUTO_PASS |
| 2.7 | 报告产出（初稿） | 按六大检测类 × 17 检测范围口径（threat_groups.yaml）聚合 |

退出码承载硬结论：0 放行 / 1 拦截 / 2 输入错误 / 3 内部错误——执行器先按退出码分类，再解析结构化输出取明细。

**阶段 3｜L2 语义深检（quiet 门控后，仅对未拦截者）**

> **【图占位｜L2 语义深检时序图】**（请替换为实际图片引用）
> 路径：`D:\codehub\AI资产\SkillAudit\.diagrams\2026-11-30_skillaudit_l2_flow\out\skillaudit_l2_flow.png`（同目录备 .svg/.drawio）

9. **quiet 门控**：AUTO_BLOCK 跳过 L2（省约 58% 判官调用量）；
10. AUTO_PASS / PENDING_REVIEW 进入 L2（内部策略 `llm_semantic` 默认开，**不暴露给平台/前端**）：
    - VerdictCache 以 (target_hash, prompt_hash, model) 三元组判重——同内容零判官调用，直接复用缓存结论；
    - 三遍独立判官 → 多数共识 + 严重级中位判决（抗单次抖动）；
    - **fail-closed**：判官异常/超时（LLMError）→ 保留 L1 结论原样重标签，绝不因外部故障放行；
11. L2 新发现经 `override_severity → normalize → apply_findings` 并入 L1 findings 后**重新 triage**；对既有 finding **只升不降**（L2 不可削弱 L1 结论）。

**阶段 4｜评分与结论定稿**

12. 扣分制：100 − Σ（CRITICAL×40 + HIGH×25 + MEDIUM×10 + LOW×3），INFO 不扣，下限 0；
13. 风险等级**绑定 decision**：AUTO_PASS→NONE / PENDING_REVIEW→SUSPECTED / AUTO_BLOCK→HIGH；不由评分反推等级（避免高分低判）。

**阶段 5｜报告落库与状态回填（原子性关键路径）**

14. 生成结构化报告 JSON：summary（基础信息 / 总体摘要 / 评分与等级 / 风险数量统计 / 六大类概览——工作台与列表直读）+ detail（威胁明细全量，压缩存储）；
15. 原始 JSON 同步落 OBS（obs_report_path——口径追溯 + 增量检测数据预留）；
16. **顺序保证**：先写报告表行（report_id 可独立存在，孤儿行可清理）→ **最后一步**原子更新扫描记录为终态（DONE + scan_status/scan_decision/risk_counts/security_score/risk_level/report_id 一次性回填）——读侧（`GET /scans/{id}`）要么读到 CHECKING、要么读到完整终态，不存在「DONE 但缺报告」的中间态；扫描记录终态更新是任务唯一提交点。

**阶段 6｜查询与回写（服务侧被动，无回调）**

17. 平台 lazy read-through 调 `GET /scans/{id}`：读到 DONE 即由平台回写自有表（见 3.2.2）；报告经 `GET /scans/{id}/report` 透传前端渲染（报告查看打点审计）；
18. 运营复审回写 `POST /scans/{id}/audit-conclusions`：仅写 manual_review / manual_reviewer / manual_reviewed_at 三审计字段，供安全运营离线误报分析；不触碰结论、规则、策略（回写≠反作用，误报治理走检测服务内部规则包版本化流程，见 3.2.3 误报治理）。

**数据库设计**（检测服务私有库）：

```sql
CREATE TABLE IF NOT EXISTS t_ai_item_scan_audit_result (
  id             CHAR(36)     NOT NULL COMMENT 'UUID（应用侧生成，时间有序）',
  item_type      VARCHAR(32) NOT NULL DEFAULT 'skills' COMMENT '资产类型，对齐平台 ItemType 枚举',
  item_id        VARCHAR(64) NOT NULL COMMENT '平台上架资产唯一ID（业务主键）',
  item_name      VARCHAR(128) NOT NULL COMMENT '资产名，仅展示，可能重名',
  item_version   VARCHAR(32) NOT NULL DEFAULT '0.0.0',
  scan_progress  VARCHAR(16) NOT NULL DEFAULT 'CHECKING' COMMENT '检测进度：CHECKING-检查中 / DONE-检查完成',
  scan_status    VARCHAR(16) NOT NULL DEFAULT 'SUCCESS' COMMENT '扫描执行状态：SUCCESS/FAILED',
  scan_decision  VARCHAR(16) NULL COMMENT '扫描结论 AUTO_PASS/AUTO_BLOCK/PENDING_REVIEW，失败时为 NULL',
  risk_counts    JSON NOT NULL COMMENT '风险计数 {"CRITICAL":0,"HIGH":0,"MEDIUM":4,"LOW":1,"INFO":0}，失败时写 {}',
  security_score INT NULL COMMENT '健康度评分 0-100，失败时为 NULL',
  risk_level     VARCHAR(16) NULL COMMENT '风险等级：NONE/SUSPECTED/HIGH，绑定 scan_decision',
  report_id      VARCHAR(64) NULL COMMENT '报告表引用，无报告时为 NULL',
  obs_report_path VARCHAR(512) NULL COMMENT '原始 JSON 报告 OBS 预存路径（增量检测数据预留）',
  manual_review  VARCHAR(16) NULL COMMENT '运营审核结论回写（仅审计）：CONFIRM_RISK/PASS',
  manual_reviewer VARCHAR(64) NULL COMMENT '审核人',
  manual_reviewed_at DATETIME NULL COMMENT '审核时间',
  scanned_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_item (item_type, item_id, item_version),
  KEY idx_progress (scan_progress),
  KEY idx_status (scan_status, scan_decision)
) COMMENT='AI资产扫描结果（检测服务私有库）';

CREATE TABLE IF NOT EXISTS t_ai_item_scan_report (
  report_id   VARCHAR(64) NOT NULL COMMENT '报告ID',
  scan_id     CHAR(36) NOT NULL COMMENT '扫描记录引用',
  summary     JSON NOT NULL COMMENT '报告摘要：基础信息/总体摘要/评分/等级/风险数量统计/六大类概览（前端工作台直读）',
  detail      LONGTEXT NOT NULL COMMENT '威胁明细等完整报告体（压缩存储），接口按需解压返回',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (report_id),
  KEY idx_scan (scan_id)
) COMMENT='AI资产安全评估报告（结构化 JSON）';
```

**接口详细设计**（检测服务，内部机机面，全部为功能命名占位，**过架构 Sub-TMG 评审后定稿**）：

| # | 接口 | 方法与路径 | 请求 | 响应 | 行为说明 |
|---|---|---|---|---|---|
| 1 | 提交扫描任务 | `POST /scans` | `{item_type, item_id, item_name, item_version, package:{bucket, object_key}}`（OBS 引用；semantic 不暴露，L2 为内部策略） | `202 {id, scan_progress:"CHECKING"}` | 写初始记录，异步调度，立即返回 |
| 2 | 查询扫描结果 | `GET /scans/{id}` | 路径参数 id | id / scan_progress / scan_status / scan_decision / risk_counts / security_score / risk_level / report_id | 平台 lazy 同步与运营工作台取数 |
| 3 | 查询版本扫描历史 | `GET /scans?item_type&item_id&item_version&limit&offset&sort_key&sort_dir` | Query（分页排序，limit 默认 100 / offset 默认 0） | `{total, scans:[…]}` | 支撑版本维度独立报告与历史可查 |
| 4 | 获取报告 | `GET /scans/{id}/report` | 路径参数 id | 结构化报告 JSON（summary+detail） | 平台透传给前端渲染；报告查看打点审计 |
| 5 | 审核结论回写 | `POST /scans/{id}/audit-conclusions` | `{verdict: CONFIRM_RISK│PASS, reviewer, comment?}` | 回写后的记录摘要 | **仅记录审计字段，不反作用扫描结论/规则/策略** |
| 6 | 健康检查 | `GET /health` | — | 服务与 CLI 可用性 | 已有 |

接口规范遵从：URI 名词复数小写；异步 202；失败响应体必含 `error_code`（`AIHUB.XXXXYYYY`，微服务编码待申请，行动项）/`error_msg` 且配 4XX/5XX；成功响应不含错误码、无 data 包装直接以资源为根。检测服务为内部机机接口，**不暴露到任何对外面**（不入 openapi-guest/auth/web-manager），不需要 X-AIHub-Source。



## 4 性能设计（必填项）

| 项          | 设计                                                         |
| ----------- | ------------------------------------------------------------ |
| 扫描并发    | 并发执行任务上限按 L2 判官配额定（初值 10，可配置），超出任务排队；队列积压深度监控告警 |
| L2 成本控制 | quiet 门控（AUTO_BLOCK 不进 L2，省约 58% 调用）；VerdictCache 以 (target_hash, prompt_hash, model) 三元组判重，同内容零判官调用 |
| 报告体量    | 摘要与明细拆表：summary JSON 直读（工作台/列表场景），detail 压缩存储按需解压（报告页场景）；单报告体量上限校验 |
| 状态同步    | lazy read-through 只在作者/运营查看时触发，读多场景由平台已定格字段承接；游客面零实时调用 |
| 包拉取      | OBS 临时凭据拉取，检测服务侧不做包持久化（解包到临时区，扫描完清理） |

扫描为异步后台任务，不在发布请求关键路径上同步等待；提交接口响应仅做落库+调度，毫秒级。

---

## 5 可靠可用设计自检（必填项）

### 5.1 重试与降级

| 故障                                           | 处理                                                         |
| ---------------------------------------------- | ------------------------------------------------------------ |
| 提交扫描瞬时失败                               | 平台自动重试 1 次（间隔退避）                                |
| 扫描执行失败/超时（TIMEOUT/输入错误/内部错误） | scan_status=FAILED、无结论；转**人工审核兜底 + 告警**，作者无感；不自动放行、不无限阻塞（fail-safe-to-human） |
| L2 判官服务故障                                | 检测服务内部 fail-closed：回落 L1 结论原样重标签，不因外部故障放行 |
| 检测服务整体不可用                             | 特性开关可灰度/关闭；降级口径：发布流程转人工审核兜底 + 告警 |
| 平台重启漏写状态                               | 无轮询链路则无漏写；兜底对账：低频任务扫超期 CHECKING 记录回查（可选加固项） |

### 5.2 流控

| API                     | 单用户限制                  | 备注                 |
| ----------------------- | --------------------------- | -------------------- |
| POST /scans（提交扫描） | 1 TPS                       | 发布为低频操作       |
| GET /scans/*（查询类）  | 10 QPS                      | 前端页面刷新轮询高频 |
| 并发执行任务            | 服务级上限 10（按 L2 配额） | 超出排队             |

数值均可配置；流控保护检测服务与判官配额不被单用户刷爆。

### 5.3 监控指标

| 指标                  | 统计算法                                                     |
| --------------------- | ------------------------------------------------------------ |
| 扫描任务总数 / 成功率 | 接口与任务日志聚合                                           |
| 扫描时长 P95 / 最大   | 任务开始-结束耗时分布                                        |
| L2 判官调用失败率     | LLMError 占比（fail-closed 触发率）                          |
| 队列积压深度          | CHECKING 状态存量与等待时长                                  |
| 报告生成失败率        | 任务成功但报告落库/落 OBS 失败占比                           |
| 结论分布              | AUTO_PASS / PENDING_REVIEW / AUTO_BLOCK / FAILED 占比（BI 运营数据） |

### 5.4 告警清单

| 告警                              | 级别 | 触发                       | 自动清除     |
| --------------------------------- | ---- | -------------------------- | ------------ |
| 检测服务不可用（health 连续失败） | 严重 | 健康探测失败 N 次          | 是（恢复后） |
| 队列积压超阈值                    | 重要 | CHECKING 存量 > 阈值且持续 | 是           |
| 扫描失败率突增                    | 重要 | 滑动窗口失败率 > 阈值      | 是           |
| 报告生成失败                      | 重要 | 单任务成功但报告缺失       | 否（需人工） |

---

## 6 安全隐私设计（必填项）

### 6.1 威胁建模

**特性级自检**：本特性新增外部实体（无）；**新增组件与信任边界接口：安全检测服务（内部机机面）**——按模版要求需开展增量 Low Level 威胁分析（SecDesigner 工具，行动项：联系架构师/安全 SE）。初步识别的风险与消减：

| 风险                                                    | 消减措施                                                     |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| 恶意 Skill 包攻击检测服务（zip 炸弹/路径穿越/恶意载荷） | `_assert_safe_entry` 安全解包校验（已有）+ 解包限量 + 子进程隔离 + 超时保护 + 解包临时区扫描后清理 |
| 内部接口被越权调用                                      | 检测服务仅内网部署，仅平台服务可路由；遵循现有机机认证基线；不暴露任何对外面 |
| 报告信息泄露（含作者资产内容片段）                      | 报告仅经平台服务透传，平台按用户身份鉴权（作者/使用者两档可见性过滤在平台侧）；报告查看打点审计 |
| 供应链风险（规则包被篡改）                              | 规则包独立哈希 + baseline 三重哈希绑定 + `verify-baseline` 巡检（已有） |

**安全设计要点**：前后台校验一致（平台侧两档结论过滤为服务端过滤，前端仅渲染）；CEL 门控求值器白名单化（已有，杜绝任意表达式执行）；数据流不新增个人数据。

### 6.2 安全隐私设计

- **认证**：不新增人机认证机制；机机认证遵循现有基线（见 2.3）；
- **越权**：新增接口均为内部机机面，无终端用户直连；平台面向前端的报告透传按「作者全量 / 使用者两档」服务端过滤，横向越权由平台 IAM action（`aihub:item:*` 读写分离）控制；
- **审计日志**：报告查看打点、审核结论回写记录（含审核人六要素）；
- **隐私**：不涉及新增隐私数据收集（产品说明书明确）；原始 JSON 报告 OBS 预存仅含资产内容衍生的检测数据，不含用户个人数据；PIA/隐私声明无需更新。

---

## 7 文档设计（可选项）

不涉及：本特性不新增对外协议/文档；安全评估报告的免责声明文案已由产品定义（见 3.2.1）。资料 story 由接口人统一分配（行动项）。

---
