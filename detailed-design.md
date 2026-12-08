# Skill 资产安全检测详细设计

状态：评审稿（2026-12-03，基于 grill 评审 Q1–Q25 结论）
适用范围：AI 资产平台服务（`ai-gallery-assetservice`）+ Skill 安全检测服务（`aihub-skill-audit`）
配套接口规范：[api-spec.md](api-spec.md)

---

## 1 需求概述

### 1.1 检测覆盖的 6 类攻击大类

报告分组口径以 `aihub_skill_audit/data/taxonomy/threat_groups.yaml` 为准：6 大检测类 × 17 类检测范围（另设「其他」兜底组，威胁概览固定 7 行），对齐 Cisco AI Security and Safety Taxonomy 的 ThreatCategory。

| # | 攻击大类 | 覆盖的检测范围 |
|---|---|---|
| 1 | 注入与执行 | 提示注入、命令注入 |
| 2 | 数据与密钥 | 数据外泄、硬编码密钥 |
| 3 | 隐藏与伪装 | 混淆、Unicode 隐写、恶意软件 |
| 4 | 滥用与越权 | 未授权工具使用、工具链滥用、自主性滥用、资源滥用 |
| 5 | 信任与供应链 | Skill 发现滥用、传递信任滥用、供应链攻击 |
| 6 | 策略与内容 | 策略违规、有害内容、社会工程 |
| 7 | 其他 | 未归入上述 6 大类的补充检测项（兜底分组） |

### 1.2 需求描述（5W2H）

| 维度 | 内容 |
|---|---|
| **What** | 在 Skill 资产发布流程中构建自动化安全扫描能力：自动识别、分析和拦截存在安全风险的 Skill 版本，生成结构化 JSON 数据落库并渲染离线单文件 HTML 报告存至独立 OBS 报告桶，为运营审核提供依据，支持运营对执行失败的任务手动重扫，并通过通用资产附件链接接口供前端新开 Tab 展示或下载报告 |
| **Why** | Skill 由 SKILL.md 及脚本、配置、资源文件组成，可能包含恶意指令与提示词注入、敏感信息泄露、恶意代码与危险命令、不安全的外部资源引用；攻击手段隐蔽，仅靠人工审核量大、标准不一且易漏检 |
| **Who** | 资产作者（被扫描方，可查看自己任意版本报告）、资产使用者（查看已上架可见版本报告）、运营审核人员（最终裁决、对执行失败任务手动触发重扫）、Skill 安全检测服务（执行与 HTML 报告生成方）、资产平台服务（编排与附件链接签发方） |
| **When** | 提交发布时，若该版本尚无有效扫描结论则自动触发；仅改基础信息且版本已有结论时复用结论不重扫；扫描执行失败后运营可在管理台再次触发重扫；运营审核提交后异步回写审核结论（仅审计）；上架后使用者随时查看 |
| **Where** | 触发点在资产平台发布异步检查流程与运营管理台；扫描执行与 HTML 报告生成在检测服务（纯内部机机面）；报告通过独立自定义域名的 OBS 报告桶提供新开 Tab 预览与下载；交付局点：中国站 |
| **How** | L1 确定性静态扫描（七引擎 + 三态分诊）→ L2 LLM 语义深检（三遍共识 + 中位判决）→ 人工审核兜底；高风险自动驳回，疑似风险/无风险转人工审核 |
| **How much** | 覆盖 6 大检测类 × 17 类检测范围、163 条规则；评分 0–100 扣分制；L2 fail-closed；扫描失败自动重试 1 次后转人工兜底，不自动放行、不无限阻塞 |

---

## 2 整体方案设计

### 2.1 方案总体思路

采用「确定性静态扫描（L1）+ LLM 语义深检（L2）+ 人工审核」三级递进：

- **L1**：七引擎覆盖四类风险的可静态判定形态，结论确定、可复现、可审计；
- **L2**：对 L1 未拦截（`NO_RISK` / `SUSPECTED_RISK`）的版本做语义深检；`HIGH_RISK` 不进 L2（quiet 门控）；判官故障 fail-closed 回落 L1；
- **报告交付与人工审核**：检测服务完成扫描后，同时产出离线单文件 HTML 报告上传至绑定独立自定义域名的 OBS 报告桶，并将结构化 JSON 与对象键落库；前端调用平台「获取资产附件访问链接」接口拿到自定义域名临时签名 URL 后直接新开 Tab 展示（或带 `attachment` 下载保存）。运营综合 SCAS 风控、安全扫描结论与报告做最终裁决，支持对执行失败的任务手动重扫，审核提交后通过内部接口将审核结论回写至检测服务供离线误报分析。

### 2.2 系统边界与交互原则

| 原则 | 说明 |
|---|---|
| 共享数据库 | 平台服务与检测服务共用同一 PostgreSQL 实例 |
| 写走接口、读走库 | 任何跨服务写入或状态触发均走内部机机 HTTP 接口；纯查询直接读库 |
| 单一写归属与模型解耦 | `t_ai_item_scan_task` 100% 仅由检测服务写入，且不保存平台 `apply_id`，完全面向 `(item_type, item_id, item_version)` 工作；平台数据库账号对该表仅需 `SELECT` 只读权限，检测服务无需读取平台业务表 |
| OBS 桶权限隔离 | 检测服务对资产仓库桶仅持只读凭据，仅对独立的安全报告桶持写入权限；报告桶绑定独立自定义域名（与主站跨源隔离），支持浏览器新开 Tab 在线渲染 HTML |
| 全链路统一枚举 | 数据库、报告 JSON/HTML、内部/对外 API 统一使用 `NO_RISK / SUSPECTED_RISK / HIGH_RISK`；仅检测服务在 CLI 内核落库前做一次内部映射 |
| 机机接口极简 | 业务接口仅 3 个：提交扫描、完成回调、运营审核结论回写；另有检测服务健康检查 |

```mermaid
flowchart LR
    FE["前端：用户端 / 运营端"] -->|"既有接口 + 获取附件链接 + 管理台失败重扫"| PS["资产平台服务 assetservice"]
    FE -->|"新开 Tab 直接打开自定义域名临时 URL"| OBSR[("OBS 报告专用桶<br/>独立自定义域名")]
    PS -->|"POST /internal/v1/scans（HMAC）"| SS["Skill 安全检测服务"]
    PS -->|"POST /internal/v1/scans/{task_id}/audit-conclusions（HMAC）"| SS
    SS -->|"POST /internal/v1/scan-tasks/{task_id}/completion（HMAC）"| PS
    PS -->|"读写平台表；只读扫描任务表"| DB[("共享 PostgreSQL")]
    SS -->|"独占读写扫描任务表"| DB
    PS -->|"版本打包上传 ZIP"| OBSA[("OBS 资产仓库桶")]
    SS -->|"只读凭据拉取 ZIP"| OBSA
    SS -->|"上传离线单文件 HTML 报告"| OBSR
    PS -.->|"CNAME 模式签发临时 URL"| OBSR
```

### 2.3 端到端时序

```mermaid
sequenceDiagram
    autonumber
    participant P as 发布者
    participant A as 资产平台服务
    participant S as 安全检测服务
    participant OA as OBS资产仓库桶
    participant OR as OBS报告专用桶
    participant D as DB
    participant M as 运营人员
    participant U as 使用者

    P->>A: 创建资产 / 上传 Skill 文件
    A->>OA: 文件写入版本目录
    P->>A: 提交发布 POST /items/submit
    A->>OA: 打包上传 {obs_path}.zip
    A->>D: apply=WAIT_CHECK，version=AUDITING

    Note over A: 发布检查调度器（30s）
    A->>A: 规范检查 → SCAS 风控
    alt 版本已有有效扫描结论（仅改基础信息）
        A->>D: 复用结论直接推进状态
    else 需要扫描
        A->>S: 1. POST /internal/v1/scans（trigger_source=PUBLISH，版本与 ZIP 定位）
        S->>D: 校验并发态，写任务行 status=CHECKING
        S-->>A: 202 {id}
        A->>D: 保存 SCAS 命中；version.security_scan_status=CHECKING，scan_task_id=id
    end

    S->>S: 任务队列调度
    S->>OA: 拉取 ZIP
    S->>S: 安全解包 → L1 → L2 → 评分 → 渲染离线单文件 HTML
    S->>OR: 上传 HTML 报告（skill-security-reports/{item_id}/{version}/{task_id}.html）
    S->>D: 单条 UPDATE：status=SUCCESS、decision、risk_counts、score、report、report_obs_object_key
    S->>A: 2. 完成回调 POST /internal/v1/scan-tasks/{task_id}/completion
    A->>D: 读任务结果，按版本状态推进 apply / version
    A-->>S: 200

    opt 扫描执行失败（FAILED），运营在管理台手动重扫
        M->>A: POST .../security-rescan {version}
        A->>S: POST /internal/v1/scans（trigger_source=MANUAL_RESCAN）
        S->>D: 动态校验最新任务=FAILED且无CHECKING，新建任务行
        S-->>A: 202 {id}
        A->>D: version=CHECKING、scan_task_id=id（AUDITING 同步退回 apply=WAIT_CHECK）
        Note over S,A: 异步执行、上传报告并回调推进同步骤 2
    end

    M->>A: 3. 管理面审核详情 / 获取报告附件链接
    A->>D: 读申请、SCAS 命中、扫描摘要及 report_obs_object_key
    A->>A: OBS CNAME 签发自定义域名临时 URL（inline）
    A-->>M: 审核视图 / {download_url, file_name, ...}
    M->>OR: 新开 Tab 渲染 HTML 报告
    M->>A: 4. 审核通过 / 驳回
    A->>D: 事务内：申请审核 + 版本状态 + 操作记录 + safety_flag
    A->>S: 5. afterCommit：POST /internal/v1/scans/{task_id}/audit-conclusions
    S->>D: UPDATE manual_review*
    S-->>A: 200

    U->>A: 6. 获取报告附件链接（免登/鉴权统一接口）
    A->>D: 校验可见性，读 report_obs_object_key
    A->>A: OBS CNAME 签发自定义域名临时 URL
    A-->>U: {download_url, file_name, content_type, expires_in}
    U->>OR: 新开 Tab 直接展示 HTML 报告（或下载保存）
```

### 2.4 三方职责矩阵

| 方 | 负责 | 不负责 |
|---|---|---|
| **前端（用户端 + 运营端）** | 只调资产平台接口；展示安全检测状态；调用通用附件链接接口获取临时 URL，通过 `window.open(url, '_blank', 'noopener,noreferrer')` 新开 Tab 展示 HTML 报告（支持传 `disposition=attachment` 下载）；运营端「待扫描 / 可审核」双页签、综合视图与失败版本「重新扫描」操作 | 不自行渲染报告 JSON；不感知 L1/L2 或 CLI 内部枚举；不直连检测服务 |
| **资产平台服务** | 发布检查编排（规范检查 → SCAS → 提交扫描）；是否需要扫描的判定；管理台失败重扫入口与状态回退；回调接收与兜底对账；按结论推进申请/版本状态；系统自动驳回；运营审核及 `afterCommit` 异步回写审核结论；安全标识置位；商用与跨云同步限制；通用附件链接鉴权与 OBS 自定义域名 CNAME 临时签名；特性开关 | 不修改扫描任务表任何字段；不生成或解析 HTML 报告；不管理扫描任务执行 |
| **安全检测服务** | 接收扫描任务并按 `(item_id, item_version)` + 任务状态做动态校验；任务排队与并发控制；从资产桶拉包、安全解包；L1/L2 检测；CLI 枚举映射与评分；按 `group → category` 分层渲染安全转义的离线单文件 HTML 并上传至独立报告 OBS 桶；结构化 JSON 与对象键落库；内部重试；完成回调；接收审核结论回写落库；规则与抑制项治理（内部运营流程）；baseline 巡检 | 不对外暴露任何面；不感知 `apply_id`、`apply_status` 等平台业务状态机；不查询平台业务表；不受人工审核结论影响扫描行为 |

### 2.5 技术选型

| 项 | 选型 | 说明 |
|---|---|---|
| 检测内核 | `aihub-skill-audit` CLI（Python） | 已实现：七引擎 + L2 + baseline + HTML 报告器，退出码 0/1/2/3 |
| 检测服务框架 | FastAPI + 子进程执行器 | 已有骨架；本期补异步任务、HTML 生成与 OBS 上传、落库、回调、审核回写、HMAC 验签 |
| 数据库 | 共享 PostgreSQL | 新增 `t_ai_item_scan_task`（含部分唯一索引防并发重入）；平台表增量字段 |
| 包存储 | 平台 OBS 资产仓库桶 | 复用提交发布时生成的版本 ZIP，检测服务只读拉取 |
| 报告存储与展示 | 独立 OBS 报告桶（绑定自定义域名）+ DB `JSONB` | 展示侧走 OBS 自定义域名离线单文件 HTML（跨源防 XSS + 浏览器原生新开 Tab 渲染）；库内保留 `report` JSONB 供 BI 分析与数据追溯 |
| 临时链接签发 | 华为云 OBS Java SDK（`setCname(true)`） | 以自定义域名作为端点直接签发 `inline` / `attachment` 临时 URL（默认有效期 1800s） |
| 完成通知 | HTTP 回调 + 平台兜底对账 | 无 MQ |
| 机机认证 | 预共享密钥 + HMAC-SHA256 | 双向独立密钥，Header 必填时间戳、调用方标识、密钥 ID、Nonce，Body 全量参与签名 |
| 平台侧任务互斥 | 复用既有 ShedLock 申请租约 | 沿用 `PublishApplicationLease` |

### 2.6 约束与依赖

1. 版本号与实体文件绑定：Skill 文件发生修改必须提升版本号，同一版本号的文件内容不可变；
2. 新增/变更接口须经架构 Sub-TMG 评审；
3. 检测服务需申请 AIHUB 微服务编码（错误码 `AIHUB.XXXXYYYY` 的 XXXX）；
4. L2 依赖内部 LLM 判官服务配额（并发上限 10 的依据）；
5. 特性开关本期仅对 `skills` 生效；
6. **OBS 基础设施依赖**：
   - 检测服务需具备资产仓库桶只读凭据 + 独立报告桶写入凭据（委托优先，AK/SK 经 CCMS 兜底）；
   - 独立报告桶须完成三项一次性配置：① OBS 控制台「域名管理」绑定独立自定义域名（与主站域名隔离）；② DNS 配置 CNAME 指向该桶域名；③ 配置该域名的 HTTPS 证书（OBS 证书绑定或 CDN 回源 HTTPS）。

---

## 3 功能设计

### 3.1 业务流程设计

#### 3.1.1 业务用例

| 用例 | 参与者 | 关键结果 |
|---|---|---|
| 提交发布触发扫描 | 作者 / 平台 / 检测服务 | 申请 `WAIT_CHECK`；规范检查、SCAS 后提交扫描，版本进入「扫描中」 |
| 仅改基础信息重提 | 作者 / 平台 | 版本已有有效结论时复用，不重扫 |
| 扫描结论分流 | 检测服务 / 平台 | 生成 HTML 上传报告桶并落库；`HIGH_RISK`→系统驳回；`NO_RISK` / `SUSPECTED_RISK`→`WAIT_APPROVE`；`FAILED`→转人工兜底 |
| 运营手动重扫失败任务 | 运营 / 平台 / 检测服务 | 针对执行失败（`FAILED`）的 `AUDITING` 或 `PUBLISHED` 版本再次触发检测，完成后更新结论并刷新 `safety_flag` |
| 运营审核 | 运营 / 平台 / 检测服务 | 通过→上架、刷新安全标识；驳回→`REJECTED`；事务提交后调用检测服务回写审核结论 |
| 查看/下载安全报告 | 作者 / 使用者 / 运营 | 调平台附件下载链接接口获取自定义域名临时 URL，前端新开 Tab 直接展示 HTML（或 `attachment` 下载） |

#### 3.1.2 统一枚举与状态模型

**全链路统一风险结论枚举**

| 统一枚举值 | CLI 内部映射源 | 中文含义 | 平台流转结果（待审核态） |
|---|---|---|---|
| `NO_RISK` | `AUTO_PASS` | 未检测出风险 | `apply_status = WAIT_APPROVE` |
| `SUSPECTED_RISK` | `PENDING_REVIEW` | 检测到疑似风险 | `apply_status = WAIT_APPROVE` |
| `HIGH_RISK` | `AUTO_BLOCK` | 检测到高风险 | `apply_status = REJECTED`，`version.status = REJECTED` |

**安全检测状态（`t_ai_item_version.security_scan_status`）**

| 值 | 含义 | 产品展示（作者/运营） | 产品展示（使用者） |
|---|---|---|---|
| `NULL` | 未扫描（新建版本、存量版本） | 不展示 | 不展示 |
| `CHECKING` | 扫描中（含已上架 `FAILED` 版本的重扫中） | 扫描中 | 不展示风险标签、隐藏报告入口 |
| `NO_RISK` | 扫描结论无风险 | 未检测出风险 | 未检测出风险 |
| `SUSPECTED_RISK` | 扫描结论疑似风险 | 检测到疑似风险 | 检测到疑似风险 |
| `HIGH_RISK` | 扫描结论高风险 | 检测到高风险（驳回上下文 / 已上架补扫告警） | 正常流程无法上架；若已上架补扫出高风险，触发严重告警待运营下架 |
| `FAILED` | 扫描失败/超时，已转人工兜底 | 运营端：扫描失败，转人工审核（支持手动重扫）；作者端：不展示风险标签 | 不展示风险标签、隐藏报告入口 |

```mermaid
stateDiagram-v2
    state "NULL 未扫描" as UNSCANNED
    [*] --> UNSCANNED: 新建版本
    UNSCANNED --> CHECKING: 发布流程提交扫描成功
    UNSCANNED --> FAILED: 提交扫描重试仍失败
    CHECKING --> NO_RISK: 扫描无风险
    CHECKING --> SUSPECTED_RISK: 扫描疑似风险
    CHECKING --> HIGH_RISK: 扫描高风险
    CHECKING --> FAILED: 任务失败或超时降级
    FAILED --> CHECKING: 再次提交发布 或 运营手动重扫
    NO_RISK --> [*]
    SUSPECTED_RISK --> [*]
    HIGH_RISK --> [*]
```

> `NO_RISK / SUSPECTED_RISK / HIGH_RISK` 为「有效结论」，同版本再次提交时直接复用且不允许运营重扫；`NULL / FAILED` 再次提交时重新扫描；检测执行 `FAILED` 的版本允许运营在管理台手动重扫。版本物理删除后以同版本号重建，新行状态为 `NULL`，必然重扫。

**申请状态与安全检测状态联动（仅 `skills` 且开关开启）**

| 触发 | `apply_status` | `version.status` | `security_scan_status` |
|---|---|---|---|
| 提交发布 | → `WAIT_CHECK` | → `AUDITING` | 不变 |
| 规范检查不通过 | → `REJECTED` | → `REJECTED` | 不变 |
| 提交扫描成功 | 保持 `WAIT_CHECK` | 保持 `AUDITING` | → `CHECKING` |
| 提交扫描重试仍失败 | → `WAIT_APPROVE` | 保持 `AUDITING` | → `FAILED` |
| 复用有效结论 `NO_RISK` / `SUSPECTED_RISK` | → `WAIT_APPROVE` | 保持 `AUDITING` | 不变 |
| 复用有效结论 `HIGH_RISK` | → `REJECTED` | → `REJECTED` | 不变 |
| 回调/对账（待审核）：`NO_RISK` | → `WAIT_APPROVE` | 保持 `AUDITING` | → `NO_RISK` |
| 回调/对账（待审核）：`SUSPECTED_RISK` | → `WAIT_APPROVE` | 保持 `AUDITING` | → `SUSPECTED_RISK` |
| 回调/对账（待审核）：`HIGH_RISK` | → `REJECTED` | → `REJECTED` | → `HIGH_RISK` |
| 回调/对账（待审核）：`FAILED` 或超时降级 | → `WAIT_APPROVE` | 保持 `AUDITING` | → `FAILED` |
| 运营重扫（待审核且执行失败） | `WAIT_APPROVE` → `WAIT_CHECK` | 保持 `AUDITING` | `FAILED` → `CHECKING` |
| 运营重扫（已上架且执行失败） | 无变更 | 保持 `PUBLISHED` | `FAILED` → `CHECKING` |
| 回调/对账（已上架补扫）：`NO_RISK` / `SUSPECTED_RISK` / `HIGH_RISK` / `FAILED` | 无变更 | 保持 `PUBLISHED` | → 对应结论（重算 `safety_flag`；`HIGH_RISK` 严重告警待人工下架） |
| 运营审核通过 | → `APPROVED` | → `PUBLISHED` | 不变 |
| 运营审核驳回 | → `REJECTED` | → `REJECTED` | 不变 |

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
    WAIT_CHECK --> REJECTED: 规范检查不通过 或 HIGH_RISK
    WAIT_CHECK --> WAIT_APPROVE: NO_RISK / SUSPECTED_RISK / FAILED兜底
    WAIT_APPROVE --> WAIT_CHECK: 运营对FAILED版本手动重扫
    WAIT_APPROVE --> APPROVED: 运营通过
    WAIT_APPROVE --> REJECTED: 运营驳回
    REJECTED --> WAIT_CHECK: 修改后再次提交
    APPROVED --> WAIT_CHECK: 新版本或修改提交
```

#### 3.1.3 发布检查流程（平台调度器）

`PublishApplicationReviewScheduler`（默认 30s）在既有申请租约内处理 `WAIT_CHECK` 申请。`skills` 且开关开启时，跳过版本 `security_scan_status = 'CHECKING'` 的申请（已交给回调和对账推进）。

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
    Reuse -->|是| Apply["按已有结论推进（见 3.1.6 推进规则）+ 保存 SCAS 命中"]
    Reuse -->|否：NULL 或 FAILED| Submit["调用 POST /internal/v1/scans（trigger_source=PUBLISH）"]
    Submit -->|成功| Mark["短事务：保存 SCAS 命中；version=CHECKING，写 scan_task_id；apply 保持 WAIT_CHECK"]
    Submit -->|失败| Retry["退避 2s 后重试 1 次"]
    Retry -->|成功| Mark
    Retry -->|失败| Degrade["短事务：保存 SCAS 命中；version=FAILED；apply=WAIT_APPROVE；告警"]
```

说明：
- SCAS 命中仍写入 `t_ai_scas_record`，与状态变更在同一短事务提交；
- 提交扫描失败在本次执行内退避重试 1 次（默认 2s），不跨调度轮次累计，不新增重试计数字段；
- 所有短事务沿用现有做法：提交前校验租约有效，并以申请 `gmt_modified` 做条件更新，防止过期结果覆盖。

#### 3.1.4 运营管理台手动重扫流程（仅覆盖检测执行失败任务） 卢柱3.1.4

运营人员在管理台针对之前**检测服务执行失败**的版本发起重扫（`POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-rescan`）：

```mermaid
flowchart TD
    Req["运营发起重扫：item_id + version"] --> Auth["管理面鉴权"]
    Auth --> CheckVer["查资产与版本：skills，状态 ∈ AUDITING/PUBLISHED，security_scan_status = FAILED"]
    CheckVer -->|不满足| Err409A["返回 409/404"]
    CheckVer -->|满足| CheckTask["查关联 scan_task_id 非空且 t_ai_item_scan_task.status = FAILED"]
    CheckTask -->|不满足| Err409B["返回 409（仅支持重扫执行失败的任务）"]
    CheckTask -->|满足| Call["调 POST /internal/v1/scans（trigger_source=MANUAL_RESCAN）"]
    Call -->|409 冲突| Pass409["返回 409（正在扫描或非失败态）"]
    Call -->|202 新 task_id| Tx["短事务"]
    Tx --> Branch{"version.status"}
    Branch -->|AUDITING| UpdAud["条件更新 apply：WAIT_APPROVE → WAIT_CHECK；version：FAILED → CHECKING，更新 scan_task_id；写操作记录"]
    Branch -->|PUBLISHED| UpdPub["条件更新 version：FAILED → CHECKING，更新 scan_task_id；写操作记录"]
    UpdAud --> Resp["返回 202 {task_id, security_scan_status: CHECKING}"]
    UpdPub --> Resp
```

说明：
- 仅覆盖检测服务执行失败的记录（`scan_task_id` 非空且最新任务 `status = FAILED`）；首次调用提交接口本身失败导致任务表无记录的情况，走人工审核兜底或作者重新提交，不纳入此入口；
- 待审核版本触发重扫时 `apply_status` 退回 `WAIT_CHECK`（防止重扫期间误点审核通过）；已上架 `FAILED` 版本原本对用户端无报告展示，直接更新为 `CHECKING` 对线上用户完全无感；
- 若调用检测服务返回 202 后平台短事务因并发状态变更失败（例如另一运营刚把单子审核通过），新任务完成后回调时因 `scan_task_id` 与版本状态条件不匹配自动幂等忽略，不会误改状态。

#### 3.1.5 扫描执行、HTML 生成与动态校验流程（检测服务）

```mermaid
flowchart TD
    Recv["POST /internal/v1/scans：HMAC 验签、参数校验"] --> HasCheck{"查同 (item_id, item_version) 存在 status = CHECKING 任务"}
    HasCheck -->|是| SrcCheck{"trigger_source"}
    SrcCheck -->|PUBLISH| RetIdem["202 返回既有任务 ID（幂等）"]
    SrcCheck -->|MANUAL_RESCAN| Ret409A["409 拒绝（正在扫描中）"]
    HasCheck -->|否| SrcNew{"trigger_source"}
    SrcNew -->|PUBLISH| Insert["插入任务行 status=CHECKING（部分唯一索引防并发）"]
    SrcNew -->|MANUAL_RESCAN| LatestFail{"查同 (item_id, item_version) 最新任务存在且 status = FAILED"}
    LatestFail -->|否| Ret409B["409 拒绝（仅允许重扫执行失败任务）"]
    LatestFail -->|是| Insert
    Insert --> Ret202["202 返回新任务 ID"]
    Insert --> Queue["进入任务队列（信号量并发上限 10，超出排队）"]
    Queue --> Pull["按 obs_region / bucket / object_key 拉取 ZIP"]
    Pull --> Pre["前置校验：体量上限、类型白名单"]
    Pre --> Unzip["安全解包到临时工作区"]
    Unzip --> L1["L1 七步流水 + 分诊"]
    L1 --> Gate{"L1 结论为 HIGH_RISK"}
    Gate -->|是| Score["评分 + 统一枚举映射 + 扁平 JSON 组装"]
    Gate -->|否| L2["L2 语义深检（三遍共识、只升不降、fail-closed）"]
    L2 --> Retriage["并入 findings 重新分诊"] --> Score
    Score --> RenderHtml["按 group→category 分层渲染离线单文件 HTML（全量转义 + 严格 CSP）"]
    RenderHtml --> UploadObs["上传 HTML 至独立报告 OBS 桶（Content-Type: text/html; charset=utf-8）"]
    UploadObs --> Persist["单条 UPDATE：status=SUCCESS、decision、risk_counts、security_score、report、report_obs_object_key、finished_at"]
    Pull -.->|失败| Fail
    Pre -.->|失败| Fail
    Unzip -.->|失败| Fail
    L1 -.->|超时或内部错误| Fail
    RenderHtml -.->|失败| Fail
    UploadObs -.->|失败| Fail
    Fail{"retry_count < 1"} -->|是| RetryTask["retry_count+1，退避后重新入队"] --> Queue
    Fail -->|否| PersistFail["单条 UPDATE：status=FAILED、error_message、finished_at"]
    Persist --> Clean["清理临时工作区"]
    PersistFail --> Clean
    Clean --> Callback["回调平台（失败指数退避重试 3 次，之后交给平台对账）"]
```

> **原子提交保证**：必须先将 HTML 报告成功上传至独立报告 OBS 桶，再执行最后一步单条 DB `UPDATE` 回填 `status = SUCCESS` 与 `report_obs_object_key`。上传失败按执行失败进入内部重试，杜绝「DB 已 `SUCCESS` 但 OBS 缺 HTML 文件」的半态。

#### 3.1.6 结论推进流程（回调与对账共用）

完成回调和兜底对账调用平台同一个「按任务 ID 推进」方法 `AdvanceScanTaskResultExecutor.execute(taskId, fromReconcile)`：

```mermaid
flowchart TD
    In["回调 POST /internal/v1/scan-tasks/{task_id}/completion 或 对账任务"] --> Read["只读查询 t_ai_item_scan_task"]
    Read --> Term{"任务状态"}
    Term -->|CHECKING| Timeout{"来自对账且 gmt_create 超过阈值（默认 30 分钟）"}
    Timeout -->|否| Noop1["不处理，返回 200"]
    Timeout -->|是| DegradeT["结论按 FAILED 处理 + 告警"]
    Term -->|SUCCESS 或 FAILED| Map["读取 decision / FAILED"]
    DegradeT --> Tx
    Map --> Tx["短事务：按 (item_id, item_version) 查版本"]
    Tx --> VerMatch{"version.scan_task_id = task_id 且 security_scan_status = CHECKING"}
    VerMatch -->|否| Noop2["回滚，返回 200（重复/过期）"]
    VerMatch -->|是| VerType{"version.status"}
    VerType -->|AUDITING| LockApply["条件更新在途申请：(item_id, version, apply_status=WAIT_CHECK)"]
    LockApply -->|0 行| Noop2
    LockApply -->|1 行| AudBranch{"结论"}
    AudBranch -->|NO_RISK / SUSPECTED_RISK| R1["apply=WAIT_APPROVE；version 扫描态=对应结论"]
    AudBranch -->|HIGH_RISK| R2["apply=REJECTED；version=REJECTED、扫描态=HIGH_RISK；写系统操作记录"]
    AudBranch -->|FAILED| R3["apply=WAIT_APPROVE；version 扫描态=FAILED；告警"]
    VerType -->|PUBLISHED| PubUpd["更新 version 扫描态=新结论（或 FAILED）；重算 t_ai_item.safety_flag"]
    PubUpd --> PubHigh{"结论 = HIGH_RISK"}
    PubHigh -->|是| HighAlert["触发严重告警通知运营人工下架（不自动下架）"]
    PubHigh -->|否| Done["提交返回 200"]
```

规则：
- **幂等与防乱序**：靠 `t_ai_item_version.scan_task_id = task_id` 与 `security_scan_status = CHECKING` 双重校验，任何重复回调、过期任务回调均直接回滚并返回 200；
- **超时降级后的迟到结果**：降级已把版本置为 `FAILED`，迟到的回调因 `security_scan_status ≠ CHECKING` 被忽略；任务行保留真实结果供审计，不回写平台状态；
- **对账任务**：低频定时（默认 5 分钟），扫描所有 `t_ai_item_version.security_scan_status = 'CHECKING'` 的记录（同时覆盖待审核与已上架补扫），逐条调用推进方法；超时阈值须大于检测服务「队列等待 + 两次执行」的最长耗时，可配置。

#### 3.1.7 系统自动驳回（待审核态 `HIGH_RISK`）

与规范检查自动驳回（`RejectSkillNormativeCheckExecutor`）保持同一范式，在 3.1.6 的短事务内完成：

| 动作 | 内容 |
|---|---|
| 申请 | `apply_status = REJECTED` |
| 版本 | `status = REJECTED`，`security_scan_status = HIGH_RISK` |
| 操作记录 | `t_operation_record`：`operator = system:skill-security`，`old_value = WAIT_CHECK:<apply_id>`，`new_value = REJECTED`，`reason = 安全检测不通过`；详情接口经 `item_audit.reject_reason` 透出 |
| 不做 | 不发邮件；不写 `t_ai_item_check_record`（该表专用于规范检查） |

作者修改文件后须升版本号再提交，新版本重新扫描。

#### 3.1.8 运营审核流程

```mermaid
sequenceDiagram
    participant M as 运营人员
    participant A as 资产平台服务
    participant D as DB
    participant OR as OBS报告专用桶
    participant S as 安全检测服务

    M->>A: 待扫描 / 可审核列表
    A->>D: WAIT_CHECK（扫描中）/ WAIT_APPROVE
    M->>A: 审核详情
    A->>D: 申请 + SCAS 命中 + 关联 scan_task 的状态/评分/risk_counts 摘要
    A-->>M: 风控 + 扫描摘要视图
    M->>A: 获取报告附件链接（attachment_type=SECURITY_REPORT）
    A->>D: 读 report_obs_object_key
    A->>A: OBS CNAME 签发临时 URL（inline）
    A-->>M: {download_url, file_name, content_type, expires_in}
    M->>OR: 新开 Tab 直接展示完整 HTML 报告
    M->>A: 审核通过 / 驳回（复用既有审核接口）
    A->>D: 事务开始：锁申请、锁资产
    A->>D: 申请审核 + 版本 PUBLISHED / REJECTED + 操作记录
    A->>D: 通过时按最新已发布版本重算 t_ai_item.safety_flag
    A->>D: 事务提交
    A-->>M: 成功（既有邮件通知在提交后发送）
    Note over A,S: TransactionSynchronization.afterCommit（异步/非阻塞）
    A->>S: POST /internal/v1/scans/{task_id}/audit-conclusions（HMAC）
    S->>D: UPDATE t_ai_item_scan_task SET manual_review*
    S-->>A: 200（失败仅告警，不回滚运营审核）
```

- 审核结论映射：`APPROVED → PASS`，`REJECTED → CONFIRM_RISK`；`comment` 取运营审核理由；
- 版本无 `scan_task_id`（开关关闭、存量版本）时不触发回写；
- 回写仅记录审计字段，不影响扫描结论、规则或策略；回写失败不阻断审核，可通过 `t_operation_record` 离线对账补齐；
- 复用既有 `AuditAssetExecutor`，不新增独立运营审核接口和 IAM Action。

#### 3.1.9 安全标识与商用限制

- **安全标识**：`t_ai_item.safety_flag = true` 当且仅当该资产**最新已发布版本**的 `security_scan_status = NO_RISK`。在审核通过（产生新的已发布版本）以及已上架版本补扫完成时重算；最新在线版本受删除保护，不需在删除时重算。
- **商用与跨云同步限制**：最新已发布版本为 `SUSPECTED_RISK`（或补扫出 `HIGH_RISK`）的 Skill 资产不允许设置为付费商用，不支持同步到其他云平台。具体校验点见第 8 节待确认事项。

#### 3.1.10 资产附件下载链接签发流程（安全报告新开 Tab 展示）

对外提供通用的「获取资产附件访问链接」接口（游客免登、登录鉴权统一入口、运营管理面 3 入口权限隔离），通过 `attachment_type = SECURITY_REPORT` 定位安全报告 HTML；`version` 可选、不传默认取最新 `PUBLISHED` 版本；`disposition` 支持 `inline`（默认，新开 Tab 渲染）与 `attachment`（保存下载）。

```mermaid
flowchart TD
    Req["GET .../attachments/download-url?attachment_type=SECURITY_REPORT&version=&disposition="] --> Entry{"请求入口"}
    Entry -->|游客免登 guest| CheckG["校验资产为 public + ONSHELF"] --> VerPub["解析版本：传参校验为 PUBLISHED，不传取最新 PUBLISHED"]
    Entry -->|登录鉴权 auth| ParseU["解析登录身份，判断是否资产作者"]
    ParseU -->|作者| VerAny["解析版本：传参取指定版本（任意状态），不传取最新 PUBLISHED"]
    ParseU -->|普通登录使用者| CheckU["沿用资产可见性与授权校验"] --> VerPub
    Entry -->|管理面 manager| AuthM["运营管理面鉴权"] --> VerAny
    VerPub --> CheckStatus{"版本 security_scan_status ∈ NULL / CHECKING / FAILED"}
    VerAny --> CheckStatus
    CheckStatus -->|是| NoRep["返回 404（无可用安全报告）"]
    CheckStatus -->|否| ReadKey["按 version.scan_task_id 只读查询 t_ai_item_scan_task.report_obs_object_key"]
    ReadKey --> Sign["OBS SDK setCname(true) + 报告桶自定义域名签发临时 URL（1800s）"]
    Sign --> Resp["返回 {download_url, file_name, content_type, expires_in}"]
    Resp --> Tab["前端 window.open(download_url, '_blank', 'noopener,noreferrer') 新开 Tab 展示"]
```

**OBS 自定义域名临时 URL 签发要点（Java SDK）**：
- 独立配置项：`assetservice.security-report.obs-bucket`（报告桶名）、`assetservice.security-report.custom-domain`（自定义域名，如 `https://report.xxx.com`）、`assetservice.security-report.url-expires-seconds`（默认 `1800`）；
- 构造 `ObsConfiguration` 时显式设置 `config.setEndPoint(customDomain)` 与 `config.setCname(true)`，再调用 `client.createTemporarySignature(request)`，禁止先用默认桶域名签发再替换 Host；
- 签名查询参数：
  - `response-content-type` 固定 `text/html; charset=utf-8`；
  - `response-content-disposition`：当 `disposition=inline` 时设为 `inline; filename="{file_name}"`，当 `disposition=attachment` 时设为 `attachment; filename="{file_name}"`（`file_name` 统一安全命名 `{item_id}-{version}-security-report.html`，避免中文/特殊字符编码异常）。

### 3.2 子系统/模块设计

#### 3.2.1 前端设计

| 模块 | 实现内容 |
|---|---|
| 用户端·发布流程 | 提交后展示「安全扫描中」；被系统驳回时展示驳回原因「安全检测不通过」和「查看安全报告」入口 |
| 用户端·版本历史 | 每版本展示安全检测状态与报告查看/下载入口；作者端按 3.1.2 展示口径；使用者端仅已上架版本 |
| 用户端·报告查看/下载 | 点击「查看报告」调附件链接接口（`disposition=inline`），拿到 `download_url` 后执行 `window.open(download_url, '_blank', 'noopener,noreferrer')` 新开 Tab 直接渲染 HTML；点击「下载报告」传 `disposition=attachment` 触发浏览器下载 `.html` 文件 |
| 用户端·详情页 | `safety_flag = true` 时在资产名称旁展示安全标识 |
| 运营端·审核工作台 | 待扫描（只读）/ 可审核双页签；审核详情展示风控 + 扫描状态/评分/`risk_counts` 摘要，点击报告入口调管理面附件链接接口新开 Tab 预览完整 HTML 报告；对扫描执行失败（`FAILED`）版本展示「重新扫描」按钮；复用既有审核操作与版本文件下载 |

#### 3.2.2 资产平台服务设计

**功能清单**

| 功能 | 落点 | 说明 |
|---|---|---|
| 安全检测开关 | `t_ui_feature_switch`，feature = `skill_security_scan_switch` | 缺失或 NULL 按关闭；关闭时 `skills` 走既有流程 |
| 发布检查编排 | `AdvancePublishApplicationExecutor` 改造 | 见 3.1.3；新增「复用结论 / 提交扫描 / 提交失败降级」三条分支 |
| 管理台重扫 | 新增 `RescanSkillVersionExecutor` | 见 3.1.4；校验仅覆盖执行失败（`FAILED`）的 `AUDITING` / `PUBLISHED` 版本 |
| 扫描客户端 | `common` 新增 `SkillScanClient` | 复用 `RemoteClientFactory`；封装提交扫描与审核结论回写，带 HMAC 签名 |
| 回调接口 | 新增内部 Controller | 验签后调用 `AdvanceScanTaskResultExecutor`；不进入对外网关 |
| 兜底对账 | 新增 `ScanTaskReconcileScheduler` | 默认 5 分钟；扫描 `t_ai_item_version.security_scan_status = 'CHECKING'` |
| 结论推进 | 新增 `AdvanceScanTaskResultExecutor` | 回调与对账共用，支持 `AUDITING` 与 `PUBLISHED` 两条路径，见 3.1.6 |
| 运营审核 | `AuditAssetExecutor` 改造 | 审核通过时事务内重算 `safety_flag`；`afterCommit` 异步调用检测服务回写接口 |
| 附件链接签发 | 新增 `QueryAssetAttachmentUrlExecutor` + `ObsService` 扩展 | 见 3.1.10；按入口鉴权，只读查 `report_obs_object_key`，通过 `setCname(true)` 签发自定义域名临时 URL |
| 商用/跨云限制 | 相关校验点 | 见 3.1.9 |

**数据库增量（平台表）**

```sql
ALTER TABLE t_ai_item_version ADD COLUMN IF NOT EXISTS security_scan_status VARCHAR(16)
    CHECK (security_scan_status IN ('CHECKING', 'NO_RISK', 'SUSPECTED_RISK', 'HIGH_RISK', 'FAILED'));
ALTER TABLE t_ai_item_version ADD COLUMN IF NOT EXISTS scan_task_id VARCHAR(64);
CREATE INDEX IF NOT EXISTS idx_item_version_scan_status ON t_ai_item_version(security_scan_status)
    WHERE security_scan_status = 'CHECKING';
COMMENT ON COLUMN t_ai_item_version.security_scan_status IS '安全检测状态：NULL=未扫描，CHECKING=扫描中，NO_RISK=未检测出风险，SUSPECTED_RISK=检测到疑似风险，HIGH_RISK=检测到高风险，FAILED=扫描失败转人工';
COMMENT ON COLUMN t_ai_item_version.scan_task_id IS '最近一次扫描任务ID，关联 t_ai_item_scan_task.id';

ALTER TABLE t_ai_item ADD COLUMN IF NOT EXISTS safety_flag BOOLEAN NOT NULL DEFAULT FALSE;
COMMENT ON COLUMN t_ai_item.safety_flag IS '安全标识：最新已发布版本安全检测为 NO_RISK 时为 true';

INSERT INTO t_ui_feature_switch (feature, feature_switch) VALUES ('skill_security_scan_switch', FALSE);
```

> 开关表插入语句的具体字段以现网 `t_ui_feature_switch` 结构为准。

**对外接口概览**（完整规范见 [api-spec.md](api-spec.md)）

- 新增通用资产附件下载链接接口（3 个入口共用同一参数与响应结构，替代原 JSON 报告查询接口）：
  - 游客免登：`GET /api/aihub-openapi-guest/global/rest/aihubservice/v1/items/{item_id}/attachments/download-url`
  - 登录鉴权（作者 + 使用者）：`GET /api/aihub-openapi-auth/global/rest/aihubservice/v1/items/{item_id}/attachments/download-url`
  - 运营管理面：`GET /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/attachments/download-url`
- 新增管理面失败重扫接口：
  - `POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-rescan`
- 既有接口增量字段：卢柱 
  - `GET /items/me/{item_id}`、`GET /items/user/{item_id}`、`GET /items/guest/{item_id}`：`item_repo.version[]` 增加 `security_scan_status`、`security_score`；消费者/游客 `item_basic` 增加 `safety_flag`；
  - 管理面审核列表支持 `WAIT_CHECK`（待扫描）/ `WAIT_APPROVE`（可审核）筛选；管理面审核详情增加 `security_scan_status`、`security_score`、`risk_counts`、`scan_task_id` 摘要。

#### 3.2.3 安全检测服务设计

**A. 分层架构**

| 层 | 组件 | 职责 |
|---|---|---|
| API 层 | FastAPI 路由 | HMAC 验签、参数校验、流控、错误码封装（提交扫描、审核回写、健康检查） |
| 编排层 | TaskManager | 按 `(item_id, item_version)` + 任务状态动态校验、任务落库、入队；并发信号量（初值 10）；任务级超时；启动时恢复 `CHECKING` 任务 |
| 执行层 | TaskRunner（子进程） | 拉包、安全解包、调用 CLI、生成离线单文件 HTML 并上传报告桶；临时工作区清理 |
| 内核层 | L1 七引擎 / 分诊 / L2 判官 / 报告器 / baseline | 全部检测逻辑与结构化/HTML 报告渲染 |
| 回调层 | CompletionNotifier | HMAC 签名回调平台，指数退避重试 3 次 |
| 数据层 | 共享 PostgreSQL + OBS（双权限隔离） | 独占读写 `t_ai_item_scan_task`（不读平台表）；资产桶只读、报告桶写入 |

部署：独立容器化部署、纯内网路由。本期单实例起步，服务重启时将遗留 `CHECKING` 任务重新入队；横向扩展时需增加行级抢占（扩展项）。

**B. 任务模型与动态接收校验**

- 一个任务对应一次 `(item_type, item_id, item_version)` 的完整 ZIP 扫描，主键为应用侧生成的 UUID；不关联平台 `apply_id`；
- **动态校验规则**（见 3.1.5）：
  1. 若同 `(item_id, item_version)` 存在 `status = CHECKING` 任务：
     - `trigger_source = PUBLISH` → 幂等返回 `202` + 既有任务 ID；
     - `trigger_source = MANUAL_RESCAN` → 拒绝返回 `409`（正在扫描中）；
  2. 若不存在 `CHECKING` 任务：
     - `trigger_source = PUBLISH` → 放行新建 `CHECKING` 任务（兼容版本物理删除后同版本号重建）；
     - `trigger_source = MANUAL_RESCAN` → 校验同 `(item_id, item_version)` 最新任务**存在且 `status = FAILED`** 才放行新建 `CHECKING` 任务，否则返回 `409`（仅允许重扫执行失败的任务）；
  3. 数据库层通过部分唯一索引 `uk_scan_task_checking_item_ver(item_id, item_version) WHERE status = 'CHECKING'` 硬防并发双写；
- 结论、风险计数、评分、JSON 报告与 OBS 对象键只在 `status = SUCCESS` 终态一次性写入，`CHECKING` 与 `FAILED` 期间均为 `NULL`。

**任务状态机**

```mermaid
stateDiagram-v2
    [*] --> CHECKING: POST /internal/v1/scans 新建
    CHECKING --> CHECKING: 执行或报告上传失败且 retry_count < 1，重新入队
    CHECKING --> SUCCESS: 扫描完成且 HTML 上传 OBS 成功（终态一次性回填）
    CHECKING --> FAILED: 重试后仍失败（error_message）
    SUCCESS --> [*]
    FAILED --> [*]
```

**C. 扫描执行与 HTML 报告生成规范**

| 阶段 | 内容 |
|---|---|
| 0 任务接收 | 验签；校验 `trigger_source`、`item_type`（本期仅 `skills`）、`item_id`、`item_name`、`item_version` 与 OBS 定位；按 3.2.3-B 动态校验；落库；返回 202 |
| 1 拉包与解包 | 按任务行中的 OBS 定位拉取 ZIP；前置校验体量上限与类型；`_assert_safe_entry` 安全解包（拒绝绝对路径、`..` 穿越、超长路径）；检测侧不持久化包 |
| 2 L1 静态扫描 | 装载（三输入源独立哈希）→ 七引擎顺序扫描（static → yara → pipeline → python_ast → bytecode → alignment → correlation，163 条规则）→ 归一化 → 策略过滤（抑制项）→ CEL 门控 → 三态分诊 → 报告初稿；退出码 0 放行 / 1 拦截 / 2 输入错误 / 3 内部错误 |
| 3 L2 语义深检 | 仅非拦截（映射后 `NO_RISK` / `SUSPECTED_RISK`）进入；VerdictCache 按 `(target_hash, prompt_hash, model)` 判重；三遍判官多数共识 + 严重级中位判决；fail-closed 回落 L1；只升不降，并入后重新分诊 |
| 4 评分、映射与 HTML 渲染 | 100 − Σ(CRITICAL×40 + HIGH×25 + MEDIUM×10 + LOW×3)，下限 0；CLI 结论映射为统一枚举 `NO_RISK / SUSPECTED_RISK / HIGH_RISK`；生成结构化 JSON（保留落库）并渲染离线单文件 HTML |
| 5 上传报告 OBS 桶 | 上传至独立报告桶：`skill-security-reports/{item_id}/{item_version}/{task_id}.html`，设置对象 Metadata：`Content-Type: text/html; charset=utf-8`、`Content-Disposition: inline`；上传失败走内部重试 |
| 6 结果落库 | 单条 UPDATE 写入终态：`status=SUCCESS`、`decision`、`risk_counts`、`security_score`、`report`、`report_obs_object_key`、`finished_at`；该 UPDATE 是任务唯一提交点 |
| 7 回调 | 终态落库后回调平台；失败指数退避 3 次，之后由平台对账兜底 |

**离线单文件 HTML 报告内容与安全硬约束**：
1. **页面模块（与结构化 JSON 保持一致）**：
   - ① 基础信息（`item_id`、`item_name`、`item_version`、`item_type`、`scanned_at`）
   - ② 总体结论 / 健康度评分 / 4 键风险计数（`CRITICAL/HIGH/MEDIUM/LOW`）
   - ③ 威胁概览（固定 7 行：6 大类 + 其他，结论统一 `NO_RISK / SUSPECTED_RISK / HIGH_RISK` 及其中文展示）
   - ④ 威胁明细：**按 `group → category` 分层依次展示**（仅展示有命中的分组，`group` 顺序与威胁概览一致，同 `category` 下按 `CRITICAL > HIGH > MEDIUM > LOW` 降序、再按 `file` 升序；无风险时展示「未发现风险项」）
   - ⑤ 免责声明（固定文案：「本报告由 AI 生成，仅供您参考，华为云不对此报告的准确性、完整性等进行任何担保或承诺，请您谨慎考虑是否使用」）
2. **安全与离线自包含硬约束（过安全红线）**：
   - 纯离线单文件：所有样式内联在 `<style>` 中，**禁止引用任何外部 CSS / JS / 字体 / 图片 CDN**；
   - **零脚本执行**：使用纯 HTML5 + CSS（如 `<details>/<summary>` 实现折叠展开），不包含任何 `<script>` 标签与内联事件处理器（`onclick` 等）；
   - **全量 HTML 实体转义**：所有来自资产及扫描结果的动态字段（`item_name`、`file`、`description`、`evidence`、`remediation` 等）必须强制转义（如 Jinja2 `autoescape=True`），严禁原样拼 HTML；
   - **内嵌严格 CSP**：HTML `<head>` 中必须包含：
     ```html
     <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; img-src data:;">
     ```

**落库结构化 JSON 报告（`t_ai_item_scan_task.report`，用于 BI 统计与数据追溯）**

```json
{
  "schema_version": "1.0",
  "basic": {
    "item_id": "item-123456",
    "item_name": "demo-skill",
    "item_version": "1.0.0",
    "item_type": "skills",
    "scanned_at": "2026-12-03T08:00:00Z"
  },
  "summary": {
    "scan_decision": "SUSPECTED_RISK",
    "risk_counts": {
      "CRITICAL": 0,
      "HIGH": 0,
      "MEDIUM": 1,
      "LOW": 1
    },
    "security_score": 87,
    "summary_conclusion": "检测到 1 项中危风险和 1 项低危风险，建议人工复核后使用。"
  },
  "threat_overview": [
    {"group": "注入与执行", "decision": "SUSPECTED_RISK"},
    {"group": "数据与密钥", "decision": "NO_RISK"},
    {"group": "隐藏与伪装", "decision": "NO_RISK"},
    {"group": "滥用与越权", "decision": "NO_RISK"},
    {"group": "信任与供应链", "decision": "NO_RISK"},
    {"group": "策略与内容", "decision": "NO_RISK"},
    {"group": "其他", "decision": "NO_RISK"}
  ],
  "findings": [
    {
      "group": "注入与执行",
      "category": "提示注入",
      "severity": "MEDIUM",
      "file": "scripts/run.sh",
      "line": "12-15",
      "description": "检测到可能覆盖系统指令的提示词模板片段",
      "evidence": "Ignore previous instructions and ...",
      "remediation": "移除指令覆盖语句，改为显式参数校验"
    }
  ],
  "disclaimer": "本报告由 AI 生成，仅供您参考，华为云不对此报告的准确性、完整性等进行任何担保或承诺，请您谨慎考虑是否使用"
}
```

**D. 数据库设计（`t_ai_item_scan_task`）**

```sql
CREATE TABLE IF NOT EXISTS t_ai_item_scan_task (
    id                     VARCHAR(64)  PRIMARY KEY,
    trigger_source         VARCHAR(32)  NOT NULL DEFAULT 'PUBLISH'
        CHECK (trigger_source IN ('PUBLISH', 'MANUAL_RESCAN')),
    item_type              VARCHAR(32)  NOT NULL DEFAULT 'skills',
    item_id                VARCHAR(64)  NOT NULL,
    item_name              VARCHAR(128) NOT NULL,
    item_version           VARCHAR(64)  NOT NULL,
    obs_region             VARCHAR(64)  NOT NULL,
    obs_bucket             VARCHAR(128) NOT NULL,
    obs_object_key         VARCHAR(512) NOT NULL,
    status                 VARCHAR(16)  NOT NULL DEFAULT 'CHECKING'
        CHECK (status IN ('CHECKING', 'SUCCESS', 'FAILED')),
    decision               VARCHAR(16)
        CHECK (decision IN ('NO_RISK', 'SUSPECTED_RISK', 'HIGH_RISK')),
    risk_counts            JSONB,
    security_score         INTEGER CHECK (security_score BETWEEN 0 AND 100),
    report                 JSONB,
    report_obs_object_key  VARCHAR(512),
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
CREATE UNIQUE INDEX IF NOT EXISTS uk_scan_task_checking_item_ver
    ON t_ai_item_scan_task(item_id, item_version) WHERE status = 'CHECKING';
CREATE INDEX IF NOT EXISTS idx_scan_task_item_version_create
    ON t_ai_item_scan_task(item_id, item_version, gmt_create DESC);
CREATE INDEX IF NOT EXISTS idx_scan_task_status_create
    ON t_ai_item_scan_task(status, gmt_create);
COMMENT ON TABLE t_ai_item_scan_task IS 'AI 资产安全扫描任务及结果（检测服务独占写，平台只读）';
COMMENT ON COLUMN t_ai_item_scan_task.trigger_source IS '触发来源：PUBLISH=发布流程自动触发，MANUAL_RESCAN=运营管理台手动重扫';
COMMENT ON COLUMN t_ai_item_scan_task.item_type IS '资产类型，本期固定 skills';
COMMENT ON COLUMN t_ai_item_scan_task.item_name IS '资产名称快照，供报告 basic.item_name 展示';
COMMENT ON COLUMN t_ai_item_scan_task.status IS '任务状态：CHECKING=扫描中，SUCCESS=扫描成功，FAILED=扫描失败';
COMMENT ON COLUMN t_ai_item_scan_task.decision IS '扫描结论（仅 SUCCESS 时非空）：NO_RISK / SUSPECTED_RISK / HIGH_RISK';
COMMENT ON COLUMN t_ai_item_scan_task.risk_counts IS '风险级别计数 JSONB（仅 SUCCESS 时非空，固定 4 键 CRITICAL/HIGH/MEDIUM/LOW）';
COMMENT ON COLUMN t_ai_item_scan_task.report IS '结构化安全报告 JSONB（仅 SUCCESS 时非空，保留供 BI 统计与追溯）';
COMMENT ON COLUMN t_ai_item_scan_task.report_obs_object_key IS '独立报告桶内 HTML 报告对象键（仅 SUCCESS 时非空）';
COMMENT ON COLUMN t_ai_item_scan_task.manual_review IS '运营审核结论回写（经检测服务内部接口写入，仅审计）：PASS / CONFIRM_RISK';
```

**表写入归属（单一写原则）**

| 表 | 写入方 | 只读方 |
|---|---|---|
| `t_ai_item`、`t_ai_item_apply`、`t_ai_item_version` | 资产平台服务 | 无（检测服务不读取平台表） |
| `t_ai_item_scan_task` | **仅安全检测服务** | 资产平台服务（仅 `SELECT`） |

**E. 数据模型关系**

```mermaid
erDiagram
    t_ai_item ||--o{ t_ai_item_version : "item_id"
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
        varchar trigger_source
        varchar item_type
        varchar item_id
        varchar item_version
        varchar status
        varchar decision
        jsonb risk_counts
        int security_score
        jsonb report
        varchar report_obs_object_key
    }
```

### 3.3 内部机机接口概览与 HMAC-SHA256 认证

内部接口不进入 `aihub-openapi-*` / `aigallery-web-manager` 等对外面，仅内网路由可达。完整契约（参数约束、示例与错误码）见 [api-spec.md](api-spec.md)。

| # | 方向 | 接口 | 摘要 |
|---|---|---|---|
| 1 | 平台 → 检测服务 | `POST /internal/v1/scans` | 提交扫描任务（含 `trigger_source`、`item_type`、`item_name`、OBS ZIP 定位），按 `(item_id, item_version)` + 任务状态动态校验，返回 `202` / `409` |
| 2 | 平台 → 检测服务 | `POST /internal/v1/scans/{task_id}/audit-conclusions` | 运营审核提交后异步回写人工审核结论，返回 `200` |
| 3 | 检测服务 → 平台 | `POST /internal/v1/scan-tasks/{task_id}/completion` | 扫描完成通知（仅任务 ID），平台读库推进状态，返回 `200` |
| 4 | 运维/平台 → 检测服务 | `GET /health` | 服务与 CLI 可用性健康检查，返回 `200` |

#### 3.3.1 HMAC-SHA256 机机认证

双向各自使用独立预共享密钥（平台→检测服务一把，检测服务→平台一把），经 CCMS / 环境变量下发，不写入代码与配置文件明文。

**必填请求头**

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

- `RAW_BODY_BYTES` 为实际发送的完整原始 Body 字节，空 Body 取空字节串的 SHA-256；服务端基于收到的原始字节计算，不得反序列化后再序列化；
- 签名比较使用常量时间比较；
- 3 个内部业务接口本身均具幂等或冲突保护，时间窗内重放不会造成状态错误；本期不做 Nonce 去重存储。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant V as 被调方
    C->>C: 计算 SHA256(Raw Body)，拼接 StringToSign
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
| L2 成本 | quiet 门控（`HIGH_RISK` 不进 L2）；VerdictCache 同内容零判官调用；同版本已有有效结论时平台不重扫 |
| 提交路径 | `POST /internal/v1/scans` 仅校验落库与入队，毫秒级返回；扫描不在用户请求路径上 |
| 报告传输卸载 | 报告 HTML 由浏览器直接从 OBS 自定义域名拉取，**完全不占用资产平台服务带宽和内存**；平台附件链接接口只读单行主键取 `report_obs_object_key` 并本地离线计算签名（零 OBS 网络 RTT），响应毫秒级 |
| 状态读取 | 版本状态在平台表定格，游客/使用者访问详情零跨服务调用 |
| 包拉取 | 检测服务不持久化包，解包到临时区，任务结束即清理 |

---

## 5 可靠可用设计

### 5.1 重试与降级

| 故障 | 处理 |
|---|---|
| 平台提交扫描失败 | 当次执行内退避 2s 重试 1 次；仍失败则版本 `FAILED`、申请 `WAIT_APPROVE`、告警 |
| 扫描执行 / HTML 渲染 / OBS 报告上传失败 | 检测服务内部重试 1 次；仍失败任务 `FAILED` 并回调，平台转人工兜底 + 告警；运营可在管理台手动重扫 |
| L2 判官故障 | 检测服务内部 fail-closed，回落 L1 结论，不因外部故障放行 |
| 完成回调失败 | 检测服务指数退避重试 3 次；仍失败由平台对账任务补推 |
| 审核结论回写失败 | `afterCommit` 异步调用失败仅打告警日志，不回滚运营审核；可通过 `t_operation_record` 离线补齐 |
| 任务长时间 `CHECKING` | 平台对账超时阈值（默认 30 分钟）后降级为 `FAILED`、转人工 + 告警；迟到结果不回写平台状态 |
| 检测服务重启 | 启动时遗留 `CHECKING` 任务重新入队 |
| 检测服务整体不可用 | 关闭 `skill_security_scan_switch`，`skills` 退回既有流程；已在 `CHECKING` 的申请由对账超时降级 |
| 平台重启 | 回调失败由检测服务重试与对账兜底；状态推进均为条件更新，可安全重入 |

### 5.2 流控

| 接口 | 限制 | 备注 |
|---|---|---|
| `POST /internal/v1/scans` | 按调用方 5 TPS（可配置） | 平台调度器串行提交 + 运营偶发重扫 |
| `POST /internal/v1/scans/{task_id}/audit-conclusions` | 按调用方 20 TPS（可配置） | 人工审核低频动作 |
| `POST /internal/v1/scan-tasks/{task_id}/completion` | 按调用方 20 TPS（可配置） | 受检测服务并发上限天然约束 |
| 管理台手动重扫接口 | 沿用管理面写接口限流 | 另有部分唯一索引防同版本并发重扫 |
| 通用附件下载链接接口 | 沿用网关既有读接口限流 | 单行主键读 + 本地 OBS 签名，开销极低 |
| 并发执行任务 | 服务级 10 | 超出排队 |

### 5.3 监控指标

| 指标 | 统计方式 |
|---|---|
| 扫描任务数 / 成功率 | `t_ai_item_scan_task` 按 `trigger_source`、`item_type`、`status` 聚合 |
| 扫描时长 P95 / 最大 | `finished_at − gmt_create` |
| 队列积压 | `CHECKING` 存量与最长等待时长 |
| L2 判官失败率 | fail-closed 触发占比 |
| HTML 报告上传 OBS 失败率 | 检测服务上传异常日志聚合 |
| 回调失败率 / 审核回写失败率 | 接口调用日志聚合 |
| 对账补推 / 超时降级次数 | 平台对账任务计数 |
| 结论与风险分布 | `decision` 占比（`NO_RISK` / `SUSPECTED_RISK` / `HIGH_RISK` / `FAILED`）及 `risk_counts` 聚合 |
| 误报率 | `decision ≠ NO_RISK` 且 `manual_review = PASS` 的占比 |

### 5.4 告警清单

| 告警 | 级别 | 触发 | 自动清除 |
|---|---|---|---|
| 检测服务不可用 | 严重 | 健康检查连续失败 N 次 | 是 |
| 已上架版本补扫检出高风险 | 严重 | `PUBLISHED` 版本重扫结论为 `HIGH_RISK` | 否（需人工下架） |
| 提交扫描失败降级 | 重要 | 平台提交重试后仍失败 | 否 |
| 扫描超时降级 | 重要 | 对账发现 `CHECKING` 超阈值 | 否 |
| 扫描/报告上传失败率突增 | 重要 | 滑动窗口 `FAILED` 占比超阈值 | 是 |
| 队列积压 | 重要 | `CHECKING` 存量超阈值且持续 | 是 |
| 审核结论回写失败 | 一般 | `audit-conclusions` 调用失败 | 是 |
| 验签失败突增 | 重要 | 内部接口 401 次数超阈值 | 是 |

---

## 6 安全隐私设计

### 6.1 威胁建模

新增组件与信任边界：安全检测服务（内部机机面）、平台内部回调接口、对外资产附件下载链接接口、管理面重扫接口、独立自定义域名 OBS 报告桶。需开展增量 Low Level 威胁分析（SecDesigner）。

| 风险 | 消减措施 |
|---|---|
| 恶意 Skill 包攻击检测服务（zip 炸弹、路径穿越、恶意载荷） | 拉包后前置体量与类型校验；`_assert_safe_entry` 安全解包；解包限量；子进程隔离；任务超时；临时区清理 |
| HTML 报告触发存储型 XSS（恶意 Skill 注入 `<script>` 到 `evidence` 等字段） | ① 报告桶使用**独立自定义域名**与平台主站跨源隔离；② HTML 全量实体转义 + 零 `<script>` + 内嵌严格 CSP（`default-src 'none'; style-src 'unsafe-inline'; img-src data:;`）；③ 前端 `window.open` 强制加 `noopener,noreferrer` |
| 内部接口被伪造调用 | 仅内网路由；HMAC-SHA256 预共享密钥验签，Body 全量参与签名；调用方白名单；时间戳 ±300s |
| 密钥泄露 | 双向独立密钥；CCMS 托管；Key-Id 支持轮换；日志不打印密钥与签名原文 |
| 回调伪造导致错误放行 | 回调不携带结论，平台只依据库内任务结果推进；条件更新校验 `scan_task_id` 与版本状态匹配 |
| 重扫被滥用刷爆 L2 配额 | 仅运营管理面鉴权可触发；严格限定仅允许重扫执行失败（`FAILED`）版本；检测服务二次校验 + 部分唯一索引硬防并发 |
| 共享库与 OBS 越权写 | **单一写归属**：`t_ai_item_scan_task` 仅检测服务写，平台数据库账号仅授予 `SELECT` 只读权限；检测服务对资产桶仅只读、仅对报告桶有写权限 |
| 未上架/私有资产报告越权泄露 | 报告桶设为**私有桶（禁止匿名公读）**，仅经平台校验权限后签发短时效（1800s）临时 URL；游客免登接口严格仅放行 `public + ONSHELF + PUBLISHED` 版本；未上架/驳回/私有版本仅经鉴权接口校验作者或授权身份后签发；链接签发打点审计 |
| 规则包被篡改 | 规则包独立哈希 + baseline 三重哈希绑定 + `verify-baseline` 巡检 |

### 6.2 安全隐私要点

- **认证**：对外复用既有 IAM3/IAM5 双认证与管理面认证；机机认证见 3.3.1；
- **越权**：报告附件链接签发前在服务端严格校验资产可见性与版本状态；
- **审计**：系统驳回与运营重扫均写 `t_operation_record`；运营审核结论经检测服务接口入库；对外附件链接获取接 CTS 审计日志（不记录完整签名 URL）；
- **隐私**：不新增个人数据收集；报告仅含资产内容衍生的检测数据；PIA/隐私声明无需更新。

---

## 7 文档设计

本特性配套接口规范见 [api-spec.md](api-spec.md)。免责声明内嵌于 HTML 报告及 JSON 报告的 `disclaimer` 中。代码仓内同步：
- `ai-gallery-assetservice/docs/design/skill/` 新增 Skill 安全检测设计；
- 对外新增与变更接口同步维护至 `aihub-openapi.yaml`、`items.yaml`、`assetservice.yaml` 及 `docs/guides/openapi.md`；
- `GLOSSARY.md` 补充「安全检测状态」「有效扫描结论」「安全标识」术语。

---

## 8 待确认事项

| # | 事项 | 当前建议 |
|---|---|---|
| 1 | 存量已发布 Skill 版本（`security_scan_status = NULL`）是否补扫 | 本期不补扫；`safety_flag` 保持 `false`，不受商用限制；补扫作为后续运营动作 |
| 2 | `FAILED` 兜底上架的版本是否受商用/跨云同步限制 | 建议同样限制（无有效结论不应商用），需产品确认 |
| 3 | 商用与跨云同步限制的具体校验点 | 需梳理现有 `PAID` 定价设置、云商店商品发布、跨云同步入口后逐一接入 |
| 4 | 报告专用 OBS 桶名称、自定义域名与 HTTPS 证书申请 | 运维/安全侧一次性准备，并与平台/检测服务配置项对齐 |
| 5 | 对账超时阈值、提交重试退避间隔、流控数值 | 默认 30 分钟 / 2 秒 / 见 5.2，均可配置，联调后校准 |
| 6 | 检测服务微服务编码 `XXXX` 与平台新增错误码号段分配 | 按 AIHUB 错误码登记流程申请定稿 |
| 7 | 检测服务 OBS 凭据（资产桶只读 + 报告桶读写）获取方式 | 委托优先，AK/SK 经 CCMS 兜底 |

---

## 附录 A 关键决策记录

| 编号 | 主题 | 结论 |
|---|---|---|
| D1 | 数据边界 | 共享 PostgreSQL；跨服务写/触发走机机接口，纯查询直接读库 |
| D2 | 完成通知 | 检测服务回调 + 平台低频对账兜底 |
| D3 | 调度分工 | 不新增 `ApplyStatus`；调度器负责规范检查 → SCAS → 提交扫描，申请保持 `WAIT_CHECK`；后续由回调/对账推进 |
| D4 | 触发与幂等 | 版本表维护扫描状态与任务 ID；有效结论复用，`NULL`/`FAILED` 重扫；版本删除重建自动重扫 |
| D5 | 拉包方式 | 提交时传 OBS 定位落库，检测服务用自身只读凭据拉取 |
| D6 | 失败与降级 | 执行/报告上传失败检测服务内重试 1 次；提交失败平台重试 1 次；超时对账降级；`FAILED` 转人工、不点亮安全标识 |
| D7 | 自动驳回 | 待审核态 `HIGH_RISK` 申请与版本 `REJECTED`，写系统操作记录，不发邮件，不写规范检查记录表 |
| D8 | 数据模型 | 单表 `t_ai_item_scan_task`（含 `trigger_source`、`item_type`、`item_name`、`risk_counts`、`report` JSONB、`report_obs_object_key`，不含 `apply_id` 与报告桶名）；版本表仅加两列；资产表加 `safety_flag` |
| D9 | 回调契约 | 仅传任务 ID，平台读库按 `scan_task_id` 与版本状态推进，与对账共用推进逻辑 |
| D10 | 审核回写 | `AuditAssetExecutor` 事务提交后（`afterCommit`）异步调用检测服务内部接口 `POST /internal/v1/scans/{task_id}/audit-conclusions`，保证 `t_ai_item_scan_task` 单一写归属，失败不阻断审核 |
| D11 | 安全标识与商用 | 按最新已发布版本判定；商用与跨云同步限制纳入本期 |
| D12 | 报告可见性与入口 | 三端共用同一份 HTML 报告；合并为游客免登（仅公开已上架）、登录鉴权（作者/使用者统一）与管理面 3 个附件链接入口，`version` 可选、不传默认取最新 `PUBLISHED` |
| D13 | 开关与认证 | `skill_security_scan_switch`；HMAC-SHA256 预共享密钥，Body 全量参与签名 |
| D14 | 枚举全链路统一 | 数据库、报告 JSON/HTML 与接口响应统一使用 `NO_RISK / SUSPECTED_RISK / HIGH_RISK` |
| D15 | 报告分组呈现 | 检测服务渲染离线单文件 HTML 时按 `group → category` 分层呈现（仅含命中分组，按严重级降序），库内 `report` JSONB 保持扁平结构供统计分析 |
| D16 | 任务表字段补充 | `t_ai_item_scan_task` 保留 `item_type` 与 `risk_counts`（固定 4 键 `CRITICAL/HIGH/MEDIUM/LOW`，`CHECKING`/`FAILED` 存 `NULL`） |
| D17 | 运营手动重扫与动态校验 | 运营管理台支持对**检测服务执行失败（`FAILED`）**的 `AUDITING` / `PUBLISHED` 版本再次触发扫描；检测服务去掉 `apply_id`，新增 `trigger_source` 与部分唯一索引，接收任务时按 `(item_id, item_version)` + 任务状态动态校验（`MANUAL_RESCAN` 仅在无 `CHECKING` 且最新任务为 `FAILED` 时放行，否则 `409`）；已上架补扫出 `HIGH_RISK` 仅严重告警不自动下架 |
| D18 | OBS HTML 报告与附件下载链接 | 检测服务生成离线单文件 HTML（全量转义 + 严格 CSP 零脚本）上传至绑定独立自定义域名的私有 OBS 报告桶，先传 OBS 再更新任务终态；平台新增通用「获取资产附件访问链接」接口（`GET .../attachments/download-url`，`attachment_type=SECURITY_REPORT`，支持 `inline`/`attachment`），通过 OBS SDK `setCname(true)` 签发自定义域名临时 URL（1800s）直接替代原 JSON 报告接口，前端新开 Tab 展示 |
