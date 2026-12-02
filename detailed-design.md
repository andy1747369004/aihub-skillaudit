# Skill 资产安全检测详细设计

状态：评审稿（2026-12-02，基于 grill 评审 Q1–Q13 结论）
适用范围：AI 资产平台服务（`ai-gallery-assetservice`）+ Skill 安全检测服务（`aihub-skill-audit`）

---

## 1 需求概述

### 1.1 检测覆盖的 6 类攻击大类

报告分组口径以 `aihub_skill_audit/data/taxonomy/threat_groups.yaml` 为准：6 大检测类 × 17 类检测范围，对齐 Cisco AI Security and Safety Taxonomy 的 ThreatCategory。

| # | 攻击大类 | 覆盖的检测范围 |
|---|---|---|
| 1 | 注入与执行 | 提示注入、命令注入 |
| 2 | 数据与密钥 | 数据外泄、硬编码密钥 |
| 3 | 隐藏与伪装 | 混淆、Unicode 隐写、恶意软件 |
| 4 | 滥用与越权 | 未授权工具使用、工具链滥用、自主性滥用、资源滥用 |
| 5 | 信任与供应链 | Skill 发现滥用、传递信任滥用、供应链攻击 |
| 6 | 策略与内容 | 策略违规、有害内容、社会工程 |

### 1.2 需求描述（5W2H）

| 维度 | 内容 |
|---|---|
| **What** | 在 Skill 资产发布流程中构建自动化安全扫描能力：自动识别、分析和拦截存在安全风险的 Skill 版本，生成结构化 JSON 安全评估报告，为运营审核提供依据，并向作者、使用者开放报告查看 |
| **Why** | Skill 由 SKILL.md 及脚本、配置、资源文件组成，可能包含恶意指令与提示词注入、敏感信息泄露、恶意代码与危险命令、不安全的外部资源引用；攻击手段隐蔽，仅靠人工审核量大、标准不一且易漏检 |
| **Who** | 资产作者（被扫描方，可看完整报告）、资产使用者（查看已上架版本报告）、运营审核人员（最终裁决）、Skill 安全检测服务（执行方）、资产平台服务（编排与透出方） |
| **When** | 提交发布时，若该版本尚无有效扫描结论则自动触发；仅改基础信息且版本已有结论时复用结论不重扫；运营审核时回写审核结论（仅审计）；上架后使用者随时查看 |
| **Where** | 触发点在资产平台发布异步检查流程；扫描执行在检测服务（纯内部机机面）；报告由平台直接读共享库透出；交付局点：中国站 |
| **How** | L1 确定性静态扫描（七引擎 + triage 三态）→ L2 LLM 语义深检（三遍共识 + 中位判决）→ 人工审核兜底；高风险自动驳回，疑似风险/无风险转人工审核 |
| **How much** | 覆盖 6 大检测类 × 17 类检测范围、163 条规则；评分 0–100 扣分制；L2 fail-closed；扫描失败自动重试 1 次后转人工兜底，不自动放行、不无限阻塞 |

---

## 2 整体方案设计

### 2.1 方案总体思路

采用「确定性静态扫描（L1）+ LLM 语义深检（L2）+ 人工审核」三级递进：

- **L1**：七引擎覆盖四类风险的可静态判定形态，结论确定、可复现、可审计；
- **L2**：对 L1 未拦截（AUTO_PASS / PENDING_REVIEW）的版本做语义深检；AUTO_BLOCK 不进 L2（quiet 门控）；判官故障 fail-closed 回落 L1；
- **人工审核**：运营综合 SCAS 风控、安全扫描结论与报告做最终发布决策；审核结论回写扫描任务，供安全运营离线做误报分析和规则迭代。

### 2.2 系统边界与交互原则

| 原则 | 说明 |
|---|---|
| 共享数据库 | 平台服务与检测服务共用同一 PostgreSQL 实例 |
| 写走接口、读走库 | 会触发对方执行或状态流转的操作走内部机机 HTTP 接口；纯查询直接读库 |
| 被动审计字段可直写 | 运营审核结论属于平台产生、检测服务不消费的审计数据，由平台在审核事务内直接写入扫描任务表 |
| 机机接口极简 | 业务接口仅 2 个：平台→检测服务「提交扫描」、检测服务→平台「完成回调」；另有检测服务健康检查 |

```mermaid
flowchart LR
    FE["前端：用户端 / 运营端"] -->|"既有对外接口"| PS["资产平台服务 assetservice"]
    PS -->|"POST /scans（HMAC）"| SS["Skill 安全检测服务"]
    SS -->|"POST /internal/v1/scan-tasks/{id}/completion（HMAC）"| PS
    PS -->|"读写平台表；读扫描任务表；写审核审计字段"| DB[("共享 PostgreSQL")]
    SS -->|"读写扫描任务表；读申请表取资产信息"| DB
    PS -->|"版本打包上传 ZIP"| OBS[("OBS 桶")]
    SS -->|"只读凭据拉取 ZIP"| OBS
```

### 2.3 端到端时序

```mermaid
sequenceDiagram
    autonumber
    participant P as 发布者
    participant A as 资产平台服务
    participant S as 安全检测服务
    participant O as OBS桶
    participant D as DB
    participant M as 运营人员
    participant U as 使用者

    P->>A: 创建资产 / 上传 Skill 文件
    A->>O: 文件写入版本目录
    P->>A: 提交发布 POST /items/submit
    A->>O: 打包上传 {obs_path}.zip
    A->>D: apply=WAIT_CHECK，version=AUDITING

    Note over A: 发布检查调度器（30s）
    A->>A: 规范检查 → SCAS 风控
    alt 版本已有有效扫描结论（仅改基础信息）
        A->>D: 复用结论直接推进状态
    else 需要扫描
        A->>S: 1. POST /scans（apply_id、版本、ZIP 定位）
        S->>D: 写任务行 status=CHECKING
        S-->>A: 202 {id}
        A->>D: 保存 SCAS 命中；version.security_scan_status=CHECKING，scan_task_id=id
    end

    S->>S: 任务队列调度
    S->>O: 拉取 ZIP
    S->>S: 安全解包 → L1 → L2 → 评分
    S->>D: 写 status/decision/score/report
    S->>A: 2. 完成回调（仅任务 ID）
    A->>D: 读任务结果，按结论推进 apply / version
    A-->>S: 200

    M->>A: 3. 管理面审核详情
    A->>D: 读申请、SCAS 命中、扫描任务报告
    A-->>M: 综合视图
    M->>A: 4. 审核通过 / 驳回
    A->>D: 同一事务：申请审核 + 版本状态 + manual_review 回写 + safety_flag

    U->>A: 5. 查看已上架版本安全报告
    A->>D: 按可见性校验后读 report JSON
    A-->>U: 报告 JSON（前端渲染、本地导出）
```

### 2.4 三方职责矩阵

| 方 | 负责 | 不负责 |
|---|---|---|
| **前端（用户端 + 运营端）** | 只调资产平台接口；展示安全检测状态；渲染报告 JSON 与免责声明；前端本地导出报告；运营端「待扫描 / 可审核」双页签与综合视图 | 任何扫描业务逻辑；不感知 L1/L2、triage 内部口径；不直连检测服务 |
| **资产平台服务** | 发布检查编排（规范检查 → SCAS → 提交扫描）；是否需要扫描的判定；回调接收与兜底对账；按结论推进申请/版本状态；系统自动驳回；运营审核及审核结论回写；安全标识置位；商用与跨云同步限制；报告读取与可见性控制；特性开关 | 不解析、不修改报告内容；不管理扫描任务执行；不修改扫描任务的执行类字段 |
| **安全检测服务** | 接收扫描任务；任务排队与并发控制；OBS 拉包、安全解包；L1/L2 检测；评分；结果与报告落库；内部重试；完成回调；规则与抑制项治理（内部运营流程）；baseline 巡检 | 不对外暴露任何面；不感知 apply_status 等平台业务状态机；不受人工审核结论影响扫描行为 |

### 2.5 技术选型

| 项 | 选型 | 说明 |
|---|---|---|
| 检测内核 | `aihub-skill-audit` CLI（Python） | 已实现：七引擎 + L2 + baseline，退出码 0/1/2/3 |
| 检测服务框架 | FastAPI + 子进程执行器 | 已有骨架；本期补异步任务、落库、回调、验签 |
| 数据库 | 共享 PostgreSQL | 新增 `t_ai_item_scan_task`；平台表增量字段 |
| 包存储 | 平台 OBS | 复用提交发布时生成的版本 ZIP，检测服务只读拉取 |
| 报告形态 | 结构化 JSON（`JSONB` 列） | 不生成 HTML，不另存 OBS；依赖 PG TOAST 透明压缩 |
| 完成通知 | HTTP 回调 + 平台兜底对账 | 无 MQ |
| 机机认证 | 预共享密钥 + HMAC-SHA256 | 双向独立密钥，Header 带时间戳、调用方标识，Body 全量参与签名 |
| 平台侧任务互斥 | 复用既有 ShedLock 申请租约 | 沿用 `PublishApplicationLease` |

### 2.6 约束与依赖

1. 版本号与实体文件绑定：Skill 文件发生修改必须提升版本号，同一版本号的文件内容不可变；
2. 新增/变更接口须经架构 Sub-TMG 评审；
3. 检测服务需申请 AIHUB 微服务编码（错误码 `AIHUB.XXXXYYYY` 的 XXXX）；
4. L2 依赖内部 LLM 判官服务配额（并发上限 10 的依据）；
5. 特性开关本期仅对 `skills` 生效；
6. 检测服务需具备平台 OBS 桶的只读访问凭据（委托或 AK/SK，经 CCMS 管理）。

---

## 3 功能设计

### 3.1 业务流程设计

#### 3.1.1 业务用例

| 用例 | 参与者 | 关键结果 |
|---|---|---|
| 提交发布触发扫描 | 作者 / 平台 / 检测服务 | 申请 WAIT_CHECK；规范检查、SCAS 后提交扫描，版本进入「扫描中」 |
| 仅改基础信息重提 | 作者 / 平台 | 版本已有有效结论时复用，不重扫 |
| 扫描结论分流 | 检测服务 / 平台 | 高风险→系统驳回；无风险/疑似风险→WAIT_APPROVE；失败→转人工兜底 |
| 运营审核 | 运营 / 平台 | 通过→上架、刷新安全标识；驳回→REJECTED；均回写审核结论 |
| 查看安全报告 | 作者 / 使用者 / 运营 | 按身份与可见性读取报告 JSON |

#### 3.1.2 状态模型

**安全检测状态（`t_ai_item_version.security_scan_status`）**

| 值 | 含义 | 产品展示（作者/运营） | 产品展示（使用者） |
|---|---|---|---|
| `NULL` | 未扫描（新建版本、存量版本） | 不展示 | 不展示 |
| `CHECKING` | 扫描中 | 扫描中 | 不可见（未上架） |
| `NO_RISK` | 扫描结论 AUTO_PASS | 未检测出风险 | 未检测出风险 |
| `SUSPECTED_RISK` | 扫描结论 PENDING_REVIEW | 检测到疑似风险 | 检测到疑似风险 |
| `HIGH_RISK` | 扫描结论 AUTO_BLOCK | 检测到高风险（驳回上下文） | 不可见（无法上架） |
| `FAILED` | 扫描失败/超时，已转人工兜底 | 运营端：扫描失败，转人工审核；作者端：不展示风险标签 | 不展示风险标签、隐藏报告入口 |

```mermaid
stateDiagram-v2
    state "NULL 未扫描" as UNSCANNED
    [*] --> UNSCANNED: 新建版本
    UNSCANNED --> CHECKING: 提交扫描成功
    UNSCANNED --> FAILED: 提交扫描重试仍失败
    CHECKING --> NO_RISK: AUTO_PASS
    CHECKING --> SUSPECTED_RISK: PENDING_REVIEW
    CHECKING --> HIGH_RISK: AUTO_BLOCK
    CHECKING --> FAILED: 任务失败或超时降级
    FAILED --> CHECKING: 再次提交发布后重扫
    NO_RISK --> [*]
    SUSPECTED_RISK --> [*]
    HIGH_RISK --> [*]
```

> `NO_RISK / SUSPECTED_RISK / HIGH_RISK` 为「有效结论」，同版本再次提交时直接复用；`NULL / FAILED` 再次提交时重新扫描。版本物理删除后以同版本号重建，新行状态为 `NULL`，必然重扫。

**申请状态与安全检测状态联动（仅 skills 且开关开启）**

| 触发 | `apply_status` | `version.status` | `security_scan_status` |
|---|---|---|---|
| 提交发布 | → WAIT_CHECK | → AUDITING | 不变 |
| 规范检查不通过 | → REJECTED | → REJECTED | 不变 |
| 提交扫描成功 | 保持 WAIT_CHECK | 保持 AUDITING | → CHECKING |
| 提交扫描重试仍失败 | → WAIT_APPROVE | 保持 AUDITING | → FAILED |
| 复用有效结论 NO_RISK / SUSPECTED_RISK | → WAIT_APPROVE | 保持 AUDITING | 不变 |
| 复用有效结论 HIGH_RISK | → REJECTED | → REJECTED | 不变 |
| 回调/对账：AUTO_PASS | → WAIT_APPROVE | 保持 AUDITING | → NO_RISK |
| 回调/对账：PENDING_REVIEW | → WAIT_APPROVE | 保持 AUDITING | → SUSPECTED_RISK |
| 回调/对账：AUTO_BLOCK | → REJECTED | → REJECTED | → HIGH_RISK |
| 回调/对账：FAILED 或超时降级 | → WAIT_APPROVE | 保持 AUDITING | → FAILED |
| 运营审核通过 | → APPROVED | → PUBLISHED | 不变 |
| 运营审核驳回 | → REJECTED | → REJECTED | 不变 |

```mermaid
stateDiagram-v2
    [*] --> WAIT_CHECK: 提交发布
    state WAIT_CHECK {
        state "待检查" as PRE_CHECK
        state "扫描中" as SCANNING
        [*] --> PRE_CHECK
        PRE_CHECK --> SCANNING: 规范检查与SCAS完成并提交扫描
        SCANNING --> [*]
    }
    WAIT_CHECK --> REJECTED: 规范检查不通过 或 高风险
    WAIT_CHECK --> WAIT_APPROVE: 无风险 / 疑似风险 / 扫描失败兜底
    WAIT_APPROVE --> APPROVED: 运营通过
    WAIT_APPROVE --> REJECTED: 运营驳回
    REJECTED --> WAIT_CHECK: 修改后再次提交
    APPROVED --> WAIT_CHECK: 新版本或修改提交
```

#### 3.1.3 发布检查流程（平台调度器）

`PublishApplicationReviewScheduler`（默认 30s）在既有申请租约内处理 WAIT_CHECK 申请。skills 且开关开启时，跳过版本 `security_scan_status = 'CHECKING'` 的申请（已交给回调和对账推进）。

```mermaid
flowchart TD
    Start["游标分页获取 WAIT_CHECK 申请"] --> Lease{"取得申请租约"}
    Lease -->|否| Next["跳过，处理下一个"]
    Lease -->|是| Type{"skills 且安全检测开关开启"}
    Type -->|否| Legacy["既有流程：规范检查（skills）→ SCAS → WAIT_APPROVE"]
    Type -->|是| Checking{"版本 security_scan_status = CHECKING"}
    Checking -->|是| Next
    Checking -->|否| Norm["规范检查"]
    Norm -->|不通过| Reject1["短事务：REJECTED + 规范检查记录 + 操作记录"]
    Norm -->|通过或读取失败| Scas["SCAS 风控检查，收集命中记录"]
    Scas --> Reuse{"版本已有有效结论 NO_RISK / SUSPECTED_RISK / HIGH_RISK"}
    Reuse -->|是| Apply["按已有结论推进（见 3.1.5 推进规则）+ 保存 SCAS 命中"]
    Reuse -->|否：NULL 或 FAILED| Submit["调用 POST /scans"]
    Submit -->|成功| Mark["短事务：保存 SCAS 命中；version=CHECKING，写 scan_task_id；apply 保持 WAIT_CHECK"]
    Submit -->|失败| Retry["退避后重试 1 次"]
    Retry -->|成功| Mark
    Retry -->|失败| Degrade["短事务：保存 SCAS 命中；version=FAILED；apply=WAIT_APPROVE；告警"]
```

说明：
- SCAS 命中仍写入 `t_ai_scas_record`，与状态变更在同一短事务提交；
- 提交扫描失败在本次执行内退避重试 1 次（例如 2s），不跨调度轮次累计，不新增重试计数字段；
- 所有短事务沿用现有做法：提交前校验租约有效，并以申请 `gmt_modified` 做条件更新，防止过期结果覆盖。

#### 3.1.4 扫描执行流程（检测服务）

```mermaid
flowchart TD
    Recv["POST /scans：验签、参数校验"] --> Idem{"同 apply_id + item_id + item_version 存在 CHECKING 任务"}
    Idem -->|是| Return1["202 返回既有任务 ID"]
    Idem -->|否| Insert["写任务行 status=CHECKING"] --> Return2["202 返回新任务 ID"]
    Insert --> Queue["进入任务队列（信号量并发上限 10，超出排队）"]
    Queue --> Pull["按 obs_region / bucket / object_key 拉取 ZIP"]
    Pull --> Pre["前置校验：体量上限、类型白名单"]
    Pre --> Unzip["安全解包到临时工作区"]
    Unzip --> L1["L1 七步流水 + triage 三态"]
    L1 --> Gate{"AUTO_BLOCK"}
    Gate -->|是| Score["评分 + 结论定稿"]
    Gate -->|否| L2["L2 语义深检（三遍共识、只升不降、fail-closed）"]
    L2 --> Retriage["并入 findings 重新 triage"] --> Score
    Score --> Persist["单条 UPDATE：status=SUCCESS、decision、security_score、report、finished_at"]
    Pull -.->|失败| Fail
    Pre -.->|失败| Fail
    Unzip -.->|失败| Fail
    L1 -.->|超时或内部错误| Fail
    Fail{"retry_count < 1"} -->|是| RetryTask["retry_count+1，退避后重新入队"] --> Queue
    Fail -->|否| PersistFail["单条 UPDATE：status=FAILED、error_message、finished_at"]
    Persist --> Clean["清理临时工作区"]
    PersistFail --> Clean
    Clean --> Callback["回调平台（失败指数退避重试 3 次，之后交给平台对账）"]
```

#### 3.1.5 结论推进流程（回调与对账共用）

完成回调和兜底对账调用平台同一个「按任务 ID 推进」方法 `AdvanceScanTaskResult(taskId)`：

```mermaid
flowchart TD
    In["回调 POST /internal/v1/scan-tasks/{id}/completion 或 对账任务"] --> Read["读取 t_ai_item_scan_task"]
    Read --> Term{"任务状态"}
    Term -->|CHECKING| Timeout{"来自对账且 gmt_create 超过阈值（默认 30 分钟）"}
    Timeout -->|否| Noop1["不处理，返回 200"]
    Timeout -->|是| DegradeT["结论按 FAILED 处理 + 告警"]
    Term -->|SUCCESS 或 FAILED| Map["结论映射"]
    DegradeT --> Tx
    Map --> Tx["短事务"]
    Tx --> CasApply{"条件更新申请：apply_id 匹配 且 apply_status=WAIT_CHECK"}
    CasApply -->|0 行| Noop2["回滚，返回 200（重复/过期）"]
    CasApply -->|1 行| CasVer{"条件更新版本：scan_task_id=id 且 security_scan_status=CHECKING"}
    CasVer -->|0 行| Noop2
    CasVer -->|1 行| Branch{"结论"}
    Branch -->|AUTO_PASS| R1["apply=WAIT_APPROVE；version 扫描态=NO_RISK"]
    Branch -->|PENDING_REVIEW| R2["apply=WAIT_APPROVE；version 扫描态=SUSPECTED_RISK"]
    Branch -->|AUTO_BLOCK| R3["apply=REJECTED；version=REJECTED、扫描态=HIGH_RISK；写系统操作记录"]
    Branch -->|FAILED| R4["apply=WAIT_APPROVE；version 扫描态=FAILED；告警"]
```

规则：
- **加锁顺序**与 `AuditAssetExecutor` 一致：先申请，再版本；
- **幂等**：任一条件不满足即整体回滚并返回 200，检测服务据此视为回调成功；
- **超时降级后的迟到结果**：降级已把版本置为 `FAILED`，迟到的回调因 `security_scan_status ≠ CHECKING` 被忽略；任务行保留真实结果供审计，不回写平台状态；
- **对账任务**：低频定时（默认 5 分钟），扫描「apply=WAIT_CHECK 且 version.security_scan_status=CHECKING」的记录逐条调用推进方法；超时阈值需大于检测服务「队列等待 + 两次执行」的最长耗时，可配置。

#### 3.1.6 系统自动驳回（AUTO_BLOCK）

与规范检查自动驳回（`RejectSkillNormativeCheckExecutor`）保持同一范式，在 3.1.5 的短事务内完成：

| 动作 | 内容 |
|---|---|
| 申请 | `apply_status = REJECTED` |
| 版本 | `status = REJECTED`，`security_scan_status = HIGH_RISK` |
| 操作记录 | `t_operation_record`：`operator = system:skill-security`，`old_value = WAIT_CHECK:<apply_id>`，`new_value = REJECTED`，`reason = 安全检测不通过`；详情接口经 `item_audit.reject_reason` 透出 |
| 不做 | 不发邮件；不写 `t_ai_item_check_record`（该表专用于规范检查） |

作者修改文件后须升版本号再提交，新版本重新扫描。

#### 3.1.7 运营审核流程

```mermaid
sequenceDiagram
    participant M as 运营人员
    participant A as 资产平台服务
    participant D as DB

    M->>A: 待扫描 / 可审核列表
    A->>D: WAIT_CHECK（扫描中）/ WAIT_APPROVE
    M->>A: 审核详情
    A->>D: 申请 + SCAS 命中 + 关联 scan_task 的结论、评分、report
    A-->>M: 风控 + 扫描 + 报告综合视图
    M->>A: 审核通过 / 驳回（复用既有审核接口）
    A->>D: 事务开始：锁申请、锁资产
    A->>D: 申请审核 + 版本 PUBLISHED / REJECTED + 操作记录
    A->>D: UPDATE t_ai_item_scan_task SET manual_review* WHERE id = version.scan_task_id
    A->>D: 通过时按最新已发布版本重算 t_ai_item.safety_flag
    A->>D: 事务提交
    A-->>M: 成功（既有邮件通知在提交后发送）
```

- 审核结论映射：`APPROVED → PASS`，`REJECTED → CONFIRM_RISK`；`manual_review_comment` 取审核理由；
- 版本无 `scan_task_id`（开关关闭、存量版本）时不回写；
- 回写仅审计，不影响扫描结论、规则或策略；
- 复用 `AuditAssetExecutor`，不新增独立审核接口和 IAM Action。

#### 3.1.8 安全标识与商用限制

- **安全标识**：`t_ai_item.safety_flag = true` 当且仅当该资产**最新已发布版本**的 `security_scan_status = NO_RISK`。在审核通过（产生新的已发布版本）时于审核事务内重算；最新在线版本受删除保护，不需在删除时重算。
- **商用与跨云同步限制**：最新已发布版本为 `SUSPECTED_RISK` 的 Skill 资产不允许设置为付费商用，不支持同步到其他云平台（`HIGH_RISK` 版本无法上架）。具体校验点见第 8 节待确认事项。

#### 3.1.9 报告查看流程

```mermaid
flowchart TD
    Req["查看某版本安全报告"] --> Who{"调用面"}
    Who -->|作者| AuthA["校验资产作者身份"] --> AnyV["任意状态版本"]
    Who -->|运营| AuthM["管理面鉴权"] --> AnyV
    Who -->|游客 / 登录使用者| Vis["沿用资产可见性与访问权限规则"] --> Pub{"版本 status = PUBLISHED"}
    Pub -->|否| Deny["不返回"]
    Pub -->|是| Failed{"security_scan_status ∈ NULL / FAILED"}
    Failed -->|是| NoRep["无报告"]
    Failed -->|否| Read
    AnyV --> Read["按 version.scan_task_id 读 t_ai_item_scan_task.report"]
    Read --> Resp["返回完整报告 JSON + 评分 + 安全检测状态"]
```

- 三端返回同一份完整报告 JSON，不脱敏、不美化；
- 前端负责渲染与本地导出，服务端不提供文件下载接口；
- 免责声明固定文案由前端渲染：「本报告由 AI 生成，仅供您参考，华为云不对此报告的准确性、完整性等进行任何担保或承诺，请您谨慎考虑是否使用」。

### 3.2 子系统/模块设计

#### 3.2.1 前端设计

| 模块 | 实现内容 |
|---|---|
| 用户端·发布流程 | 提交后展示「安全扫描中」；被系统驳回时展示驳回原因「安全检测不通过」和完整报告入口 |
| 用户端·版本历史 | 每版本展示安全检测状态与报告入口；作者端按 3.1.2 展示口径；使用者端仅已上架版本 |
| 用户端·报告页 | 渲染报告 JSON（基础信息、总体摘要、评分与风险等级、风险数量统计、六大类概览、威胁明细、修复建议、免责声明）；本地导出 |
| 用户端·详情页 | `safety_flag = true` 时在资产名称旁展示安全标识 |
| 运营端·审核工作台 | 待扫描（只读）/ 可审核双页签；风控 + 扫描 + 报告综合视图；扫描失败标记「转人工审核」；复用既有审核操作与版本文件下载 |

#### 3.2.2 资产平台服务设计

**功能清单**

| 功能 | 落点 | 说明 |
|---|---|---|
| 安全检测开关 | `t_ui_feature_switch`，feature = `skill_security_scan_switch` | 缺失或 NULL 按关闭；关闭时 skills 走既有流程 |
| 发布检查编排 | `AdvancePublishApplicationExecutor` 改造 | 见 3.1.3；新增「复用结论 / 提交扫描 / 提交失败降级」三条分支 |
| 扫描客户端 | `common` 新增 `SkillScanClient` | 复用 `RemoteClientFactory`；HMAC 签名 |
| 回调接口 | 新增内部 Controller | 验签后调用 `AdvanceScanTaskResultExecutor`；不进入对外网关 |
| 兜底对账 | 新增 `ScanTaskReconcileScheduler` | 默认 5 分钟；多实例下由条件更新保证单次生效 |
| 结论推进 | 新增 `AdvanceScanTaskResultExecutor` | 回调与对账共用，见 3.1.5 |
| 运营审核 | `AuditAssetExecutor` 改造 | 回写 `manual_review*`；通过时重算 `safety_flag` |
| 报告透出 | 详情接口与报告查询 | 读共享库，按 3.1.9 鉴权 |
| 商用/跨云限制 | 相关校验点 | 见 3.1.8 |

**数据库增量（平台表）**

```sql
ALTER TABLE t_ai_item_version ADD COLUMN IF NOT EXISTS security_scan_status VARCHAR(16)
    CHECK (security_scan_status IN ('CHECKING', 'NO_RISK', 'SUSPECTED_RISK', 'HIGH_RISK', 'FAILED'));
ALTER TABLE t_ai_item_version ADD COLUMN IF NOT EXISTS scan_task_id VARCHAR(64);
COMMENT ON COLUMN t_ai_item_version.security_scan_status IS '安全检测状态：NULL=未扫描，CHECKING=扫描中，NO_RISK=未检测出风险，SUSPECTED_RISK=检测到疑似风险，HIGH_RISK=检测到高风险，FAILED=扫描失败转人工';
COMMENT ON COLUMN t_ai_item_version.scan_task_id IS '最近一次扫描任务ID，关联 t_ai_item_scan_task.id';

ALTER TABLE t_ai_item ADD COLUMN IF NOT EXISTS safety_flag BOOLEAN NOT NULL DEFAULT FALSE;
COMMENT ON COLUMN t_ai_item.safety_flag IS '安全标识：最新已发布版本安全检测为 NO_RISK 时为 true';

INSERT INTO t_ui_feature_switch (feature, feature_switch) VALUES ('skill_security_scan_switch', FALSE);
```

> 开关表插入语句的具体字段以现网 `t_ui_feature_switch` 结构为准。

**接口变更（面向前端，经 OpenAPI 评审定稿）**

| 接口 | 变更 |
|---|---|
| `GET /items/me/{item_id}` | `item_repo.version[]` 增加 `security_scan_status`、`security_score` |
| `GET /items/guest/{item_id}`、`GET /items/user/{item_id}` | 同上（仅已发布版本）；`item_basic` 增加 `safety_flag` |
| 安全报告查询（新增，作者面/使用者面/管理面各一） | 按 `item_id + version` 返回报告 JSON，路径命名经评审确定 |
| 管理面审核详情 | 增加安全检测状态、评分、报告 JSON |
| 管理面审核列表 | 支持待扫描（WAIT_CHECK）/ 可审核（WAIT_APPROVE）筛选 |

`security_score` 通过 `scan_task_id` 关联任务表读取，平台表不冗余存储。

#### 3.2.3 安全检测服务设计

**A. 分层架构**

| 层 | 组件 | 职责 |
|---|---|---|
| API 层 | FastAPI 路由 | HMAC 验签、参数校验、流控、错误码封装 |
| 编排层 | TaskManager | 幂等检查、任务落库、入队；并发信号量（初值 10）；任务级超时；启动时恢复 CHECKING 任务 |
| 执行层 | TaskRunner（子进程） | 拉包、安全解包、调用 CLI、采集退出码与结构化输出；临时工作区清理 |
| 内核层 | L1 七引擎 / triage / L2 判官 / 报告器 / baseline | 全部检测逻辑，不感知任务与接口 |
| 回调层 | CompletionNotifier | HMAC 签名回调平台，指数退避重试 3 次 |
| 数据层 | 共享 PostgreSQL + OBS | 任务表读写；OBS 只读拉包 |

部署：独立容器化部署、纯内网路由。本期单实例起步，服务重启时将遗留 `CHECKING` 任务重新入队；横向扩展时需增加行级抢占（扩展项）。

**B. 任务模型**

- 一个任务对应一次 `(apply_id, item_id, item_version)` 的完整 ZIP 扫描，主键为应用侧生成的 UUID；
- **幂等**：同 `(apply_id, item_id, item_version)` 存在 `CHECKING` 任务时返回既有 ID；否则一律新建任务。不对已有终态任务报 409（平台只会在版本无有效结论时提交，版本删除重建、失败重扫都需要新任务）；
- 结论与报告只在任务终态一次性写入，`CHECKING` 期间结论类字段全部为空；
- 资产名称等展示信息通过 `apply_id` 关联 `t_ai_item_apply` 读取。

**任务状态机**

```mermaid
stateDiagram-v2
    [*] --> CHECKING: POST /scans 新建
    CHECKING --> CHECKING: 执行失败且 retry_count < 1，重新入队
    CHECKING --> SUCCESS: 扫描完成（decision、score、report 一次性写入）
    CHECKING --> FAILED: 重试后仍失败（error_message）
    SUCCESS --> [*]
    FAILED --> [*]
```

**C. 扫描执行阶段**

| 阶段 | 内容 |
|---|---|
| 0 任务接收 | 验签；校验 `apply_id`、`item_id`、`item_version` 格式与 OBS 定位完整；幂等检查；落库；返回 202 |
| 1 拉包与解包 | 按任务行中的 OBS 定位拉取 ZIP；前置校验体量上限与类型；`_assert_safe_entry` 安全解包（拒绝绝对路径、`..` 穿越、超长路径）；检测侧不持久化包 |
| 2 L1 静态扫描 | 装载（三输入源独立哈希）→ 七引擎顺序扫描（static → yara → pipeline → python_ast → bytecode → alignment → correlation，163 条规则）→ 归一化 → 策略过滤（抑制项）→ CEL 门控 → triage 三态 → 报告初稿；退出码 0 放行 / 1 拦截 / 2 输入错误 / 3 内部错误 |
| 3 L2 语义深检 | 仅 AUTO_PASS / PENDING_REVIEW 进入；VerdictCache 按 `(target_hash, prompt_hash, model)` 判重；三遍判官多数共识 + 严重级中位判决；fail-closed 回落 L1；只升不降，并入后重新 triage |
| 4 评分与定稿 | 100 − Σ(CRITICAL×40 + HIGH×25 + MEDIUM×10 + LOW×3)，INFO 不扣，下限 0；风险等级绑定 decision，不由评分反推 |
| 5 结果落库 | 单条 UPDATE 写入终态：`status`、`decision`、`security_score`、`report`、`finished_at`；该 UPDATE 是任务唯一提交点，读方要么读到 CHECKING，要么读到完整终态 |
| 6 回调 | 终态落库后回调平台；失败指数退避 3 次，之后由平台对账兜底 |

**报告 JSON 结构（`report` 列）**

```json
{
  "schema_version": "1.0",
  "basic": {"item_id": "...", "item_name": "...", "item_version": "1.0.0", "scanned_at": "..."},
  "summary": {"decision": "PENDING_REVIEW", "risk_level": "SUSPECTED", "security_score": 87, "conclusion": "..."},
  "risk_counts": {"CRITICAL": 0, "HIGH": 0, "MEDIUM": 1, "LOW": 1, "INFO": 0},
  "threat_groups": [{"group": "注入与执行", "count": 1, "categories": ["提示注入"]}],
  "findings": [
    {"id": "...", "group": "...", "category": "...", "severity": "MEDIUM",
     "file": "scripts/run.sh", "line": 12, "evidence": "...", "remediation": "..."}
  ],
  "engine": {"rule_pack_version": "...", "rule_pack_hash": "...", "l2_enabled": true}
}
```

字段细节以检测内核报告器输出为准；`schema_version` 用于前后端兼容演进。

**D. 数据库设计（`t_ai_item_scan_task`）**

```sql
CREATE TABLE IF NOT EXISTS t_ai_item_scan_task (
    id                     VARCHAR(64)  PRIMARY KEY,
    apply_id               VARCHAR(64)  NOT NULL,
    item_id                VARCHAR(64)  NOT NULL,
    item_version           VARCHAR(64)  NOT NULL,
    obs_region             VARCHAR(64)  NOT NULL,
    obs_bucket             VARCHAR(128) NOT NULL,
    obs_object_key         VARCHAR(512) NOT NULL,
    status                 VARCHAR(16)  NOT NULL DEFAULT 'CHECKING'
        CHECK (status IN ('CHECKING', 'SUCCESS', 'FAILED')),
    decision               VARCHAR(16)
        CHECK (decision IN ('AUTO_PASS', 'PENDING_REVIEW', 'AUTO_BLOCK')),
    security_score         INTEGER CHECK (security_score BETWEEN 0 AND 100),
    report                 JSONB,
    retry_count            INTEGER      NOT NULL DEFAULT 0,
    error_message          TEXT,
    manual_review          VARCHAR(16)  CHECK (manual_review IN ('PASS', 'CONFIRM_RISK')),
    manual_reviewer        VARCHAR(64),
    manual_review_comment  TEXT,
    manual_reviewed_at     TIMESTAMP(6) WITH TIME ZONE,
    gmt_create             TIMESTAMP(6) WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    finished_at            TIMESTAMP(6) WITH TIME ZONE,
    gmt_modified           TIMESTAMP(6) WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX IF NOT EXISTS idx_scan_task_item_version ON t_ai_item_scan_task(item_id, item_version);
CREATE INDEX IF NOT EXISTS idx_scan_task_apply ON t_ai_item_scan_task(apply_id);
CREATE INDEX IF NOT EXISTS idx_scan_task_status_create ON t_ai_item_scan_task(status, gmt_create);
COMMENT ON TABLE t_ai_item_scan_task IS 'AI 资产安全扫描任务及结果';
COMMENT ON COLUMN t_ai_item_scan_task.status IS '任务状态：CHECKING=扫描中，SUCCESS=扫描成功，FAILED=扫描失败';
COMMENT ON COLUMN t_ai_item_scan_task.decision IS '扫描结论，仅 SUCCESS 时有值';
COMMENT ON COLUMN t_ai_item_scan_task.report IS '结构化安全报告 JSON，仅 SUCCESS 时有值';
COMMENT ON COLUMN t_ai_item_scan_task.manual_review IS '运营审核结论回写，仅审计：PASS / CONFIRM_RISK';
```

**字段写入归属**

| 字段 | 写入方 | 时机 |
|---|---|---|
| `id`、`apply_id`、`item_id`、`item_version`、`obs_*` | 检测服务 | 任务创建 |
| `status`、`decision`、`security_score`、`report`、`retry_count`、`error_message`、`finished_at` | 检测服务 | 执行过程与终态 |
| `manual_review`、`manual_reviewer`、`manual_review_comment`、`manual_reviewed_at` | 平台服务 | 运营审核事务内 |

**E. 数据模型关系**

```mermaid
erDiagram
    t_ai_item ||--o{ t_ai_item_version : "item_id"
    t_ai_item_apply ||--o{ t_ai_item_scan_task : "apply_id"
    t_ai_item_version |o--o| t_ai_item_scan_task : "scan_task_id 指向最近一次任务"
    t_ai_item_apply ||--o{ t_ai_scas_record : "apply_id"

    t_ai_item {
        varchar id PK
        boolean safety_flag
    }
    t_ai_item_version {
        varchar item_id PK
        varchar version PK
        varchar status
        varchar security_scan_status
        varchar scan_task_id
    }
    t_ai_item_apply {
        varchar apply_id PK
        varchar item_id
        varchar version
        varchar apply_status
    }
    t_ai_item_scan_task {
        varchar id PK
        varchar apply_id
        varchar item_id
        varchar item_version
        varchar status
        varchar decision
        int security_score
        jsonb report
    }
```

### 3.3 内部机机接口设计

内部接口不进入 aihub-openapi-* / aihub-web-manager 等对外面，仅内网路由可达。最终路径与错误码经架构 Sub-TMG 评审定稿。

| # | 方向 | 接口 | 请求 | 响应 | 说明 |
|---|---|---|---|---|---|
| 1 | 平台 → 检测服务 | `POST /scans` | `{apply_id, item_id, item_version, package: {region, bucket, object_key}}` | `202 {id, status: "CHECKING"}` | 幂等见 3.2.3-B；`object_key` 指向 `{version.obs_path}.zip` |
| 2 | 检测服务 → 平台 | `POST /internal/v1/scan-tasks/{id}/completion` | 空 Body 或 `{id}` | `200 {}` | 平台读库推进；重复、过期均返回 200 |
| 3 | 平台/运维 → 检测服务 | `GET /health` | — | 服务与 CLI 可用性 | 已有 |

**错误码（检测服务，XXXX 待微服务编码申请）**

| 场景 | HTTP | error_code |
|---|---|---|
| 参数校验失败 | 400 | AIHUB.XXXX0001 |
| 验签失败 / 时间戳超窗 | 401 | AIHUB.XXXX0002 |
| 触发流控 | 429 | AIHUB.XXXX0004 |
| 服务内部错误 | 500 | AIHUB.XXXX0500 |

平台回调接口的验签失败、参数错误沿用 assetservice（0001）错误码体系新增。失败响应体含 `error_code`、`error_msg`；成功响应直接以资源为根。

#### 3.3.1 HMAC-SHA256 机机认证

双向各自使用独立的预共享密钥（平台→检测服务一把，检测服务→平台一把），经 CCMS / 环境变量下发，不写入代码与配置文件明文。

**请求头（均必填）**

| Header | 说明 |
|---|---|
| `X-AIHub-Caller` | 业务/调用方标识，如 `aihub-assetservice`、`aihub-skill-audit`；服务端按白名单校验 |
| `X-AIHub-Key-Id` | 密钥标识，支持密钥轮换期间新旧密钥并存 |
| `X-AIHub-Timestamp` | 毫秒级 Unix 时间戳；与服务端时间偏差超过 ±300s 拒绝 |
| `X-AIHub-Nonce` | 随机串（UUID），参与签名，增加签名唯一性 |
| `X-AIHub-Signature` | `Base64(HMAC-SHA256(secret, StringToSign))` |

**待签名串**

```text
StringToSign = HTTP_METHOD + "\n"
             + REQUEST_PATH + "\n"
             + X-AIHub-Timestamp + "\n"
             + X-AIHub-Caller + "\n"
             + X-AIHub-Nonce + "\n"
             + HexLower(SHA256(RAW_BODY_BYTES))
```

- `RAW_BODY_BYTES` 为实际发送的完整原始 Body 字节，空 Body 取空字节串的摘要；服务端必须基于收到的原始字节计算，不得反序列化后再序列化；
- 签名比较使用常量时间比较；
- 两个业务接口本身幂等，重放在时间窗内不会造成状态错误；本期不做 Nonce 去重存储。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant V as 被调方
    C->>C: 计算 SHA256(Body)，拼接 StringToSign
    C->>C: HMAC-SHA256(secret, StringToSign) → Base64
    C->>V: 请求 + 5 个 X-AIHub-* Header + 原始 Body
    V->>V: 校验 Caller 白名单与 Key-Id
    V->>V: 校验时间戳 ±300s
    V->>V: 基于原始 Body 重算签名，常量时间比较
    alt 校验通过
        V-->>C: 业务处理结果
    else 任一校验失败
        V-->>C: 401 + error_code
    end
```

---

## 4 性能设计

| 项 | 设计 |
|---|---|
| 扫描并发 | 服务级上限按 L2 判官配额定（初值 10，可配置），超出排队不拒单；队列积压监控告警 |
| L2 成本 | quiet 门控（AUTO_BLOCK 不进 L2）；VerdictCache 同内容零判官调用；同版本已有结论时平台不再提交扫描 |
| 提交路径 | `POST /scans` 仅落库与入队，毫秒级返回；扫描不在用户请求路径上 |
| 报告读取 | `report` 为 `JSONB`，PG TOAST 透明压缩；列表场景只读 `security_scan_status` 与 `security_score`，详情/报告页才读 `report` |
| 状态读取 | 版本状态在平台表定格，游客/使用者访问零跨服务调用 |
| 包拉取 | 检测服务不持久化包，解包到临时区，任务结束即清理 |

---

## 5 可靠可用设计

### 5.1 重试与降级

| 故障 | 处理 |
|---|---|
| 平台提交扫描失败 | 当次执行内退避重试 1 次；仍失败则版本 FAILED、申请 WAIT_APPROVE、告警 |
| 扫描执行失败/超时 | 检测服务内部重试 1 次；仍失败任务 FAILED 并回调，平台转人工兜底 + 告警 |
| L2 判官故障 | 检测服务内部 fail-closed，回落 L1 结论，不因外部故障放行 |
| 回调失败 | 检测服务指数退避重试 3 次；仍失败由平台对账任务补推 |
| 任务长时间 CHECKING | 平台对账超时阈值（默认 30 分钟）后降级为 FAILED、转人工 + 告警；迟到结果不回写平台状态 |
| 检测服务重启 | 启动时遗留 CHECKING 任务重新入队 |
| 检测服务整体不可用 | 关闭 `skill_security_scan_switch`，skills 退回既有流程；已在 CHECKING 的申请由对账超时降级 |
| 平台重启 | 回调失败由检测服务重试兜底，再由对账兜底；状态推进均为条件更新，可安全重入 |

### 5.2 流控

| 接口 | 限制 | 备注 |
|---|---|---|
| `POST /scans` | 按调用方 5 TPS（可配置） | 平台调度器串行提交，正常远低于上限 |
| 完成回调 | 按调用方 20 TPS（可配置） | 受检测服务并发上限天然约束 |
| 并发执行任务 | 服务级 10 | 超出排队 |

### 5.3 监控指标

| 指标 | 统计方式 |
|---|---|
| 扫描任务数 / 成功率 | 任务表按 status 聚合 |
| 扫描时长 P95 / 最大 | `finished_at − gmt_create` |
| 队列积压 | CHECKING 存量与最长等待时长 |
| L2 判官失败率 | fail-closed 触发占比 |
| 回调失败率 | 回调最终失败次数 |
| 对账补推 / 超时降级次数 | 平台对账任务计数 |
| 结论分布 | AUTO_PASS / PENDING_REVIEW / AUTO_BLOCK / FAILED 占比 |
| 误报率 | `decision ≠ AUTO_PASS` 且 `manual_review = PASS` 的占比 |

### 5.4 告警清单

| 告警 | 级别 | 触发 | 自动清除 |
|---|---|---|---|
| 检测服务不可用 | 严重 | 健康检查连续失败 N 次 | 是 |
| 提交扫描失败降级 | 重要 | 平台提交重试后仍失败 | 否 |
| 扫描超时降级 | 重要 | 对账发现 CHECKING 超阈值 | 否 |
| 扫描失败率突增 | 重要 | 滑动窗口 FAILED 占比超阈值 | 是 |
| 队列积压 | 重要 | CHECKING 存量超阈值且持续 | 是 |
| 验签失败突增 | 重要 | 401 次数超阈值 | 是 |

---

## 6 安全隐私设计

### 6.1 威胁建模

新增组件与信任边界：安全检测服务（内部机机面）、平台内部回调接口。需开展增量 Low Level 威胁分析（SecDesigner）。

| 风险 | 消减措施 |
|---|---|
| 恶意 Skill 包攻击检测服务（zip 炸弹、路径穿越、恶意载荷） | 拉包后前置体量与类型校验；`_assert_safe_entry` 安全解包；解包限量；子进程隔离；任务超时；临时区清理 |
| 内部接口被伪造调用 | 仅内网路由；HMAC-SHA256 预共享密钥验签，Body 全量参与签名；调用方白名单；时间戳 ±300s |
| 密钥泄露 | 双向独立密钥；CCMS 托管；Key-Id 支持轮换；日志不打印密钥与签名原文 |
| 回调伪造导致错误放行 | 回调不携带结论，平台只依据库内任务结果推进；条件更新校验任务与版本、申请匹配 |
| 共享库越权写 | 字段写入归属明确（3.2.3-D）；平台仅写 `manual_review*` 字段；建议按服务分配数据库账号并最小授权 |
| 报告信息泄露 | 使用者仅可查看已上架、且资产本身可见的版本报告；作者面校验作者身份；管理面走既有运营鉴权；报告查看打点审计 |
| 规则包被篡改 | 规则包独立哈希 + baseline 三重哈希绑定 + `verify-baseline` 巡检 |

### 6.2 安全隐私要点

- **认证**：不新增人机认证；机机认证见 3.3.1；
- **越权**：报告可见性在服务端判定，前端仅渲染；
- **审计**：系统驳回写 `t_operation_record`；运营审核结论回写任务表；报告查看打点；
- **隐私**：不新增个人数据收集；报告仅含资产内容衍生的检测数据；PIA/隐私声明无需更新。

---

## 7 文档设计

本特性不新增对外协议文档。免责声明文案由产品定义（见 3.1.9）。代码仓内同步：
- `ai-gallery-assetservice/docs/design/skill/` 新增 Skill 安全检测设计（落地时由本文裁剪）；
- 内部接口与 OpenAPI 变更记录更新 `docs/guides/openapi.md`；
- `GLOSSARY.md` 补充「安全检测状态」「有效扫描结论」「安全标识」术语。

---

## 8 待确认事项

| # | 事项 | 当前建议 |
|---|---|---|
| 1 | 存量已发布 Skill 版本（`security_scan_status = NULL`）是否补扫 | 本期不补扫；`safety_flag` 保持 false，不受商用限制；补扫作为后续运营动作 |
| 2 | `FAILED` 兜底上架的版本是否受商用/跨云同步限制 | 建议同样限制（无有效结论不应商用），需产品确认 |
| 3 | 商用与跨云同步限制的具体校验点 | 需梳理现有 PAID 定价设置、云商店商品发布、跨云同步入口后逐一接入 |
| 4 | 对账超时阈值、提交重试退避间隔、流控数值 | 默认 30 分钟 / 2 秒 / 见 5.2，均可配置，联调后校准 |
| 5 | 新增报告查询接口的路径与 IAM Action | 经 OpenAPI 评审确定 |
| 6 | 检测服务 OBS 只读凭据的获取方式 | 委托优先，AK/SK 经 CCMS 兜底 |

---

## 附录 A 关键决策记录

| 编号 | 主题 | 结论 |
|---|---|---|
| D1 | 数据边界 | 共享 PostgreSQL；写/触发走机机接口，纯查询直接读库 |
| D2 | 完成通知 | 检测服务回调 + 平台低频对账兜底 |
| D3 | 调度分工 | 不新增 ApplyStatus；调度器负责规范检查 → SCAS → 提交扫描，申请保持 WAIT_CHECK；后续由回调/对账推进 |
| D4 | 触发与幂等 | 版本表维护扫描状态与任务 ID；有效结论复用，NULL/FAILED 重扫；版本删除重建自动重扫；检测服务不对终态任务报 409 |
| D5 | 拉包方式 | 提交时传 OBS 定位落库，检测服务用自身只读凭据拉取 |
| D6 | 失败与降级 | 执行失败检测服务内重试 1 次；提交失败平台重试 1 次；超时对账降级；FAILED 转人工、不点亮安全标识 |
| D7 | 自动驳回 | 申请与版本 REJECTED，写系统操作记录，不发邮件，不写规范检查记录表 |
| D8 | 数据模型 | 单表 `t_ai_item_scan_task`，报告存 JSONB；版本表仅加两列；资产表加 `safety_flag` |
| D9 | 回调契约 | 仅传任务 ID，平台读库并条件更新，与对账共用推进逻辑 |
| D10 | 审核回写 | 审核事务内直接写任务表 `manual_review*`，不设回写接口 |
| D11 | 安全标识与商用 | 按最新已发布版本判定；商用与跨云同步限制纳入本期 |
| D12 | 报告可见性 | 三端同一份完整报告；使用者面跟随资产可见性，仅已上架版本 |
| D13 | 开关与认证 | `skill_security_scan_switch`；HMAC-SHA256 预共享密钥，Body 全量参与签名 |
