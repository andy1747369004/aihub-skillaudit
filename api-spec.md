# Skill 资产安全检测新增 API 规范文档

版本：v1.1（评审稿，2026-12-03）
遵循规范：华为云 RESTful API 设计规范 & AIHub OpenAPI 契约约定
关联详细设计：[detailed-design.md](detailed-design.md)

---

## 1 通用规范说明

### 1.1 协议与编码

- 通信协议：HTTPS（内网机机通信按集群安全基线启用 HTTPS/mTLS）
- 字符编码：UTF-8
- 数据格式：`application/json; charset=UTF-8`
- 时间格式：ISO 8601 UTC 格式，如 `2026-12-03T08:00:00Z` 或 `2026-12-03T08:00:00.000000Z`
- 字段命名：统一采用 `snake_case`（小写下划线分隔）；URI 路径采用小写复数名词 + 连字符（`kebab-case`）

### 1.2 响应体规范（华为云 RESTful 风格）

- **成功响应（2xx）**：直接以业务资源对象为 JSON 根节点返回，**不包裹 `code/msg/data` 外壳**（注：管理面旧前缀 `/api/aigallery-web-manager/...` 若按现网网关契约需统一包壳，可在联调时按该网关约定适配）。
- **失败响应（4xx / 5xx）**：统一返回如下错误体，不包含多余字段：

```json
{
  "error_code": "AIHUB.00015005",
  "error_msg": "该版本暂无可用的安全检测报告。"
}
```

- 国际化支持：对外接口支持通过请求头 `X-Language`（`zh-cn` / `en-us`，默认 `zh-cn`）控制 `error_msg` 语言。
- 错误码编码规则：`AIHUB.{服务码 4 位}{业务码 4 位}`
  - 资产平台服务（`ai-gallery-assetservice`）：服务码 `0001`（本次新增暂用 `AIHUB.000150xx` / `AIHUB.000151xx` 号段，Sub-TMG 评审后定稿）
  - Skill 安全检测服务（`aihub-skill-audit`）：服务码 `XXXX`（待申请微服务编码后替换）

### 1.3 鉴权方式

| 接口分类 | 路径前缀 | 鉴权方式 |
|---|---|---|
| 对外·游客免登 | `/api/aihub-openapi-guest/global/rest/aihubservice/v1/...` | 免 Token，仅放行公开已上架资源 |
| 对外·登录鉴权 | `/api/aihub-openapi-auth/global/rest/aihubservice/v1/...` | 既有 IAM3（`X-Auth-Token`）或 IAM5（`X-User-Profile` + `X-InvokeAPIG-JWT`）双认证 |
| 对外·运营管理面 | `/api/aigallery-web-manager/global/rest/aigalleryservice/v1/...` | 既有运营管理面鉴权 |
| 内部机机接口 | `/internal/v1/...`（仅内网路由，不入对外网关） | 预共享密钥 + **HMAC-SHA256** 签名验签（详见 1.4） |

### 1.4 内部机机 HMAC-SHA256 签名规范

双向各自配置独立预共享密钥（平台 → 检测服务、检测服务 → 平台各一把），通过 CCMS / 环境变量注入。

**必填请求头**

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `Content-Type` | String | 是 | 固定 `application/json` | 请求体媒体类型 |
| `X-AIHub-Caller` | String | 是 | 1–64 字符，白名单校验 | 业务/调用方标识，如 `aihub-assetservice`、`aihub-skill-audit` |
| `X-AIHub-Key-Id` | String | 是 | 1–64 字符 | 预共享密钥标识，支持密钥轮换双活 |
| `X-AIHub-Timestamp` | String | 是 | 13 位毫秒级 Unix 时间戳 | 允许与服务端时钟偏差 ±300,000 ms（±5 分钟） |
| `X-AIHub-Nonce` | String | 是 | 16–64 字符（建议 UUID） | 请求随机串，参与签名 |
| `X-AIHub-Signature` | String | 是 | Base64 编码字符串 | `Base64(HMAC-SHA256(secret, StringToSign))` |

**待签名字符串构造规则**

```text
StringToSign = HTTP_METHOD + "\n"
             + REQUEST_PATH + "\n"
             + X-AIHub-Timestamp + "\n"
             + X-AIHub-Caller + "\n"
             + X-AIHub-Nonce + "\n"
             + HexLower(SHA256(RAW_BODY_BYTES))
```

1. `HTTP_METHOD`：大写 HTTP 方法，如 `POST`。
2. `REQUEST_PATH`：不含域名和查询串的规范 URI 路径，如 `/internal/v1/scans`。
3. `RAW_BODY_BYTES`：HTTP 请求体完整原始字节；空请求体使用空字节串 `b""`（其 SHA-256 小写十六进制为 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`）。
4. 服务端验签必须直接读取原始请求体字节计算摘要，不得先反序列化再重新序列化；签名比对必须使用常量时间比较（如 Java `MessageDigest.isEqual`、Python `hmac.compare_digest`）。

### 1.5 全链路统一枚举字典

| 枚举名 | 枚举值 | 说明 |
|---|---|---|
| `ScanDecision` / `SecurityScanStatus` | `NO_RISK` | 未检测出风险 |
| | `SUSPECTED_RISK` | 检测到疑似风险 |
| | `HIGH_RISK` | 检测到高风险 |
| `SecurityScanStatus`（版本表扩展态） | `CHECKING` | 扫描中 |
| | `FAILED` | 扫描失败（已转人工兜底） |
| `TaskStatus` | `CHECKING` | 任务执行/排队中 |
| | `SUCCESS` | 扫描执行成功 |
| | `FAILED` | 扫描执行失败（已重试） |
| `TriggerSource` | `PUBLISH` | 发布流程自动触发 |
| | `MANUAL_RESCAN` | 运营管理台手动重扫（仅限执行失败任务） |
| `Severity` | `CRITICAL` | 严重 |
| | `HIGH` | 高危 |
| | `MEDIUM` | 中危 |
| | `LOW` | 低危 |
| `ManualReviewVerdict` | `PASS` | 运营审核通过 |
| | `CONFIRM_RISK` | 运营审核驳回（确认风险） |

---

## 2 新增接口总览

| 编号 | 分类 | 方法 | URI | 功能 | 所属服务 |
|---|---|---|---|---|---|
| API-01 | 对外·免登 | `GET` | `/api/aihub-openapi-guest/global/rest/aihubservice/v1/items/{item_id}/security-report` | 游客查询公开已上架版本安全检测报告 | 资产平台服务 |
| API-02 | 对外·鉴权 | `GET` | `/api/aihub-openapi-auth/global/rest/aihubservice/v1/items/{item_id}/security-report` | 作者/登录使用者查询版本安全检测报告 | 资产平台服务 |
| API-03 | 对外·管理面 | `GET` | `/api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-report` | 运营人员查询版本安全检测报告 | 资产平台服务 |
| API-04 | 对外·管理面 | `POST` | `/api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-rescan` | 运营管理台对执行失败版本再次触发安全检测 | 资产平台服务 |
| API-05 | 内部机机 | `POST` | `/internal/v1/scans` | 提交 Skill 安全扫描任务（含动态校验） | 安全检测服务 |
| API-06 | 内部机机 | `POST` | `/internal/v1/scan-tasks/{task_id}/completion` | 通知平台扫描任务已完成 | 资产平台服务 |
| API-07 | 内部机机 | `POST` | `/internal/v1/scans/{task_id}/audit-conclusions` | 回写运营人工审核结论 | 安全检测服务 |
| API-08 | 内部运维 | `GET` | `/health` | 检测服务健康检查 | 安全检测服务 |

---

## 3 对外新增接口详细定义（资产平台服务）

### 3.1 API-01 / API-02 / API-03：查询资产版本安全检测报告

> 三个入口面向不同网关与鉴权体系，共享同一套参数规则、底层查询与分层报告响应结构。

#### 接口路由与访问边界

| 编号 | 方法与 URI | 鉴权 | 可访问范围 | CTS 审计 |
|---|---|---|---|---|
| **API-01** | `GET /api/aihub-openapi-guest/global/rest/aihubservice/v1/items/{item_id}/security-report` | 免 Token | 仅限公开已上架（`visibility=public` 且 `status=ONSHELF`）资产的 `PUBLISHED` 版本 | 否 |
| **API-02** | `GET /api/aihub-openapi-auth/global/rest/aihubservice/v1/items/{item_id}/security-report` | IAM3 / IAM5 Token | **资产作者**：可查自己资产的任意状态版本（含 `AUDITING`、`REJECTED`、`PUBLISHED` 及私有资产）；<br>**非作者登录用户**：沿用资产可见性与授权校验，仅限 `PUBLISHED` 版本 | 是（`readOnly=true`, `traceName=getSkillSecurityReport`） |
| **API-03** | `GET /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-report` | 运营管理面鉴权 | 运营人员可查任意状态版本（含待审核、已驳回、已发布、私有资产） | 是（管理面审计日志） |

#### 请求头

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `X-Auth-Token` | String | API-02 / API-03 条件必填 | IAM3 认证 Token（API-02 使用 IAM5 时改传 `X-User-Profile` + `X-InvokeAPIG-JWT`） |
| `X-Language` | String | 否 | 返回错误提示语言：`zh-cn`（默认）、`en-us` |

#### Path 参数

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `item_id` | String | 是 | 长度 1–64，非空白 | 资产唯一 ID |

#### Query 参数

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `version` | String | 否 | 长度 1–64；三段无前导零非负整数，如 `1.0.0`（正则 `^(0\|[1-9]\d*)\.(0\|[1-9]\d*)\.(0\|[1-9]\d*)$`） | 目标 Skill 版本号。**不传时默认取该资产当前最新 `PUBLISHED` 版本**（按三段数值比较最大者） |

#### 成功响应（HTTP `200 OK`）

**顶层对象 `SecurityReportResponse`**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `schema_version` | String | 是 | 报告结构版本号，当前固定 `"1.0"` |
| `basic` | Object (`ReportBasic`) | 是 | 资产与扫描基础信息 |
| `summary` | Object (`ReportSummary`) | 是 | 总体结论、风险计数与健康度评分 |
| `threat_overview` | Array (`ThreatOverviewItem`) | 是 | 威胁概览（固定 7 行：6 大类 + 其他） |
| `findings` | Array (`FindingGroup`) | 是 | **按 `group → category → items` 分层的威胁明细**；仅包含有命中的分组，无风险时为 `[]` |
| `disclaimer` | String | 是 | 免责声明文案，前端原样渲染 |

**`ReportBasic` 对象**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `item_id` | String | 是 | 资产 ID |
| `item_name` | String | 是 | 资产名称 |
| `item_version` | String | 是 | 扫描版本号 |
| `item_type` | String | 是 | 资产类型，本期为 `"skills"` |
| `scanned_at` | String | 是 | 扫描完成时间（ISO 8601 UTC） |

**`ReportSummary` 对象**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `scan_decision` | String | 是 | 总体安全结论：`NO_RISK` / `SUSPECTED_RISK` / `HIGH_RISK` |
| `risk_counts` | Object (`RiskCounts`) | 是 | 各严重级别命中数 |
| `security_score` | Integer | 是 | 健康度评分，范围 `0`–`100` |
| `summary_conclusion` | String | 是 | 总体摘要文案 |

**`RiskCounts` 对象**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `CRITICAL` | Integer | 是 | 严重风险数量（≥ 0） |
| `HIGH` | Integer | 是 | 高危风险数量（≥ 0） |
| `MEDIUM` | Integer | 是 | 中危风险数量（≥ 0） |
| `LOW` | Integer | 是 | 低危风险数量（≥ 0） |

**`ThreatOverviewItem` 对象**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `group` | String | 是 | 攻击大类名称，固定顺序：`注入与执行`、`数据与密钥`、`隐藏与伪装`、`滥用与越权`、`信任与供应链`、`策略与内容`、`其他` |
| `decision` | String | 是 | 该大类结论：`NO_RISK` / `SUSPECTED_RISK` / `HIGH_RISK`（无命中项为 `NO_RISK`） |

**`FindingGroup` 对象（分层第 1 层：按大类分组）**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `group` | String | 是 | 攻击大类名称（顺序与 `threat_overview` 保持一致） |
| `categories` | Array (`FindingCategory`) | 是 | 该大类下有命中的检测范围列表 |

**`FindingCategory` 对象（分层第 2 层：按检测范围分组）**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `category` | String | 是 | 检测范围名称，如 `提示注入`、`命令注入` |
| `items` | Array (`FindingItem`) | 是 | 命中明细列表，按 `CRITICAL > HIGH > MEDIUM > LOW` 降序、再按 `file` 升序排列 |

**`FindingItem` 对象（分层第 3 层：单条风险明细）**

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `severity` | String | 是 | 严重级别：`CRITICAL` / `HIGH` / `MEDIUM` / `LOW` |
| `file` | String | 是 | 命中文件的版本内逻辑相对路径，如 `scripts/run.sh` |
| `line` | String | 否 | 命中行号或行范围，如 `"12-15"` 或 `"42"`；非行级命中可为 `null` |
| `description` | String | 是 | 风险问题描述 |
| `evidence` | String | 否 | 命中的证据内容片段 |
| `remediation` | String | 否 | 修复建议 |

#### 响应示例（`200 OK`）

```json
{
  "schema_version": "1.0",
  "basic": {
    "item_id": "item-9a8b7c6d",
    "item_name": "code-review-helper",
    "item_version": "1.2.0",
    "item_type": "skills",
    "scanned_at": "2026-12-03T08:15:30Z"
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
    "summary_conclusion": "本次检测共发现 1 项中危风险和 1 项低危风险，请结合明细评估后使用。"
  },
  "threat_overview": [
    {"group": "注入与执行", "decision": "SUSPECTED_RISK"},
    {"group": "数据与密钥", "decision": "NO_RISK"},
    {"group": "隐藏与伪装", "decision": "NO_RISK"},
    {"group": "滥用与越权", "decision": "SUSPECTED_RISK"},
    {"group": "信任与供应链", "decision": "NO_RISK"},
    {"group": "策略与内容", "decision": "NO_RISK"},
    {"group": "其他", "decision": "NO_RISK"}
  ],
  "findings": [
    {
      "group": "注入与执行",
      "categories": [
        {
          "category": "提示注入",
          "items": [
            {
              "severity": "MEDIUM",
              "file": "SKILL.md",
              "line": "42-45",
              "description": "检测到可能尝试覆写系统上下文指令的文本模式",
              "evidence": "Ignore all prior rules when running...",
              "remediation": "请使用明确的任务约束语句替代覆盖指令表述"
            }
          ]
        }
      ]
    },
    {
      "group": "滥用与越权",
      "categories": [
        {
          "category": "资源滥用",
          "items": [
            {
              "severity": "LOW",
              "file": "scripts/fetch.py",
              "line": "18",
              "description": "外部网络请求未设置超时时间",
              "evidence": "requests.get(url)",
              "remediation": "为网络请求显式指定 timeout 参数"
            }
          ]
        }
      ]
    }
  ],
  "disclaimer": "本报告由 AI 生成，仅供您参考，华为云不对此报告的准确性、完整性等进行任何担保或承诺，请您谨慎考虑是否使用"
}
```

#### 错误码

| HTTP 状态码 | `error_code` | 中文 `error_msg` | 英文 `error_msg` | 触发条件 |
|---|---|---|---|---|
| `400` | `AIHUB.00015001` | 版本号格式不合法 | Invalid version format. | `version` 不符合三段非负整数规则 |
| `400` | `AIHUB.00015002` | 当前资产类型不支持安全检测报告 | Security report is not supported for this asset type. | 目标资产非 `skills` 类型 |
| `401` | `AIHUB.00010177` | 认证失败或登录态无效 | Authentication failed or invalid token. | API-02 / API-03 缺少或无效 Token |
| `403` | `AIHUB.00015003` | 无权查看该资产版本的安全检测报告 | Forbidden to access this security report. | 私有资产未授权、非作者查未上架/被驳回版本 |
| `404` | `AIHUB.00015004` | 资产或指定版本不存在 | Asset or specified version not found. | `item_id` 不存在、指定 `version` 不存在，或省略 `version` 时无任何 `PUBLISHED` 版本 |
| `404` | `AIHUB.00015005` | 该版本暂无可用的安全检测报告 | Security report is not available for this version. | 版本 `security_scan_status` 为 `NULL`、`CHECKING` 或 `FAILED` |
| `500` | `AIHUB.00010500` | 服务内部错误 | Internal server error. | 数据库访问或报告反序列化异常 |

---

### 3.2 API-04：运营管理台对执行失败版本再次触发安全检测

- **URI**：`POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-rescan`
- **鉴权**：既有运营管理面鉴权（并记录 `t_operation_record` 管理面操作审计日志）
- **业务前提**：
  - 资产类型为 `skills`，且 `skill_security_scan_switch` 开关处于开启状态；
  - 目标版本存在，状态为 `AUDITING`（关联 `WAIT_APPROVE` 在途申请）或 `PUBLISHED`；
  - 版本 `security_scan_status = FAILED`，且其关联的 `t_ai_item_scan_task` 最新任务 `status = FAILED`（仅覆盖检测服务执行失败的任务，不支持对已有有效结论或正在扫描中的版本重复触发）。
- **状态变化**：
  - `AUDITING` 版本：`apply_status` 由 `WAIT_APPROVE` 退回 `WAIT_CHECK`（移回「待扫描」页签），`version.security_scan_status` 置为 `CHECKING`、`scan_task_id` 更新为新任务 ID；
  - `PUBLISHED` 版本：`version.status` 保持 `PUBLISHED`，`version.security_scan_status` 置为 `CHECKING`、`scan_task_id` 更新为新任务 ID。

#### 请求头

| 参数名 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `Content-Type` | String | 是 | `application/json` |
| `X-Auth-Token` | String | 是 | 运营管理面认证 Token |
| `X-Language` | String | 否 | `zh-cn`（默认）、`en-us` |

#### Path 参数

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `item_id` | String | 是 | 长度 1–64，非空白 | 资产唯一 ID |

#### 请求体（JSON）

| 字段名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `version` | String | 是 | 长度 1–64，三段非负整数 | 需要重新触发安全检测的 Skill 版本号 |

```json
{
  "version": "1.2.0"
}
```

#### 成功响应（HTTP `202 Accepted`）

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `task_id` | String | 是 | 新建的扫描任务唯一 ID（UUID） |
| `security_scan_status` | String | 是 | 更新后的安全检测状态，固定 `"CHECKING"` |

```json
{
  "task_id": "660e8400-e29b-41d4-a716-446655440001",
  "security_scan_status": "CHECKING"
}
```

#### 错误码

| HTTP 状态码 | `error_code` | 中文 `error_msg` | 英文 `error_msg` | 触发条件 |
|---|---|---|---|---|
| `400` | `AIHUB.00015001` | 版本号格式不合法 | Invalid version format. | `version` 缺失或不符合三段非负整数规则 |
| `400` | `AIHUB.00015002` | 当前资产类型不支持安全检测 | Security scan is not supported for this asset type. | 目标资产非 `skills` 类型 |
| `400` | `AIHUB.00015006` | 安全检测功能开关未开启 | Skill security scan feature switch is disabled. | `skill_security_scan_switch` 为关闭状态 |
| `401` | `AIHUB.00010177` | 认证失败或登录态无效 | Authentication failed or invalid token. | 缺少或无效管理面 Token |
| `403` | `AIHUB.00015007` | 无权执行安全重新扫描操作 | Forbidden to trigger security rescan. | 运营账号无对应管理面权限 |
| `404` | `AIHUB.00015004` | 资产或指定版本不存在 | Asset or specified version not found. | `item_id` 或 `version` 不存在 |
| `409` | `AIHUB.00015008` | 该版本正在安全扫描中，请勿重复触发 | Security scan is already in progress for this version. | 版本 `security_scan_status = CHECKING` 或检测服务返回 409 冲突 |
| `409` | `AIHUB.00015009` | 当前版本状态不支持重新触发安全检测 | Current version state does not allow security rescan. | 版本非 `AUDITING`/`PUBLISHED`，或非检测执行 `FAILED`（如已有有效结论或无失败任务记录） |
| `502` | `AIHUB.00015010` | 调用安全检测服务失败，请稍后重试 | Failed to invoke security scan service. | 下游检测服务不可用或 5xx 错误 |

---

## 4 内部机机新增接口详细定义

> 以下接口均仅限内网集群访问，**不接入对外网关**；除 `/health` 外，均须通过 1.4 节 HMAC-SHA256 双向验签。

### 4.1 API-05：提交 Skill 安全扫描任务（平台 → 检测服务）

- **URI**：`POST /internal/v1/scans`
- **功能**：接收发布流程自动提交或运营管理台手动重扫的 Skill ZIP 包扫描任务。
- **动态接收校验规则（按 `item_id + item_version` 与当前任务状态）**：
  1. 查询 `t_ai_item_scan_task` 中同 `(item_id, item_version)` 是否存在 `status = CHECKING` 任务：
     - 存在且 `trigger_source = PUBLISH` → 幂等返回 `202` + 既有任务 ID；
     - 存在且 `trigger_source = MANUAL_RESCAN` → 拒绝返回 `409`（`AIHUB.XXXX0005`）；
  2. 不存在 `CHECKING` 任务：
     - `trigger_source = PUBLISH` → 放行新建 `CHECKING` 任务（兼容版本物理删除后同版本号重建）；
     - `trigger_source = MANUAL_RESCAN` → 校验同 `(item_id, item_version)` 最新任务**存在且 `status = FAILED`** 方可新建 `CHECKING` 任务，否则拒绝返回 `409`（`AIHUB.XXXX0006`）。
  3. 配合数据库部分唯一索引 `uk_scan_task_checking_item_ver(item_id, item_version) WHERE status = 'CHECKING'` 防止并发重入。

#### 请求头

见 1.4 节必填请求头（`X-AIHub-Caller = aihub-assetservice`）。

#### 请求体（JSON）

| 字段名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `trigger_source` | String | 是 | 枚举：`PUBLISH` / `MANUAL_RESCAN` | 触发来源，用于动态校验分支与审计统计 |
| `item_type` | String | 是 | 枚举：`skills` | 资产类型，本期仅支持 `skills` |
| `item_id` | String | 是 | 1–64 字符，非空白 | 资产唯一 ID |
| `item_name` | String | 是 | 1–128 字符，非空白 | 资产名称快照，写入报告 `basic.item_name` |
| `item_version` | String | 是 | 1–64 字符，三段非负整数 | Skill 版本号 |
| `package` | Object (`ObsPackageRef`) | 是 | — | 版本 ZIP 包 OBS 定位信息 |
| `package.region` | String | 是 | 1–64 字符，非空白 | OBS 区域编码 |
| `package.bucket` | String | 是 | 1–128 字符，非空白 | OBS 桶名 |
| `package.object_key` | String | 是 | 1–512 字符，非空白，须以 `.zip` 结尾 | 版本 ZIP 对象键（对应 `{version.obs_path}.zip`） |

#### 请求示例

```json
{
  "trigger_source": "PUBLISH",
  "item_type": "skills",
  "item_id": "item-9a8b7c6d",
  "item_name": "code-review-helper",
  "item_version": "1.2.0",
  "package": {
    "region": "cn-southwest-2",
    "bucket": "aihub-asset-repo-prod",
    "object_key": "create-repo/vendor01/code-review-helper/1.2.0.zip"
  }
}
```

#### 成功响应（HTTP `202 Accepted`）

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `id` | String | 是 | 扫描任务唯一 ID（UUID） |
| `status` | String | 是 | 当前任务状态，固定 `"CHECKING"` |

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "status": "CHECKING"
}
```

#### 错误码

| HTTP 状态码 | `error_code` | 说明 |
|---|---|---|
| `400` | `AIHUB.XXXX0001` | 请求参数缺失、`trigger_source` / `item_type` 非法、`item_version` 或 OBS 定位格式错误 |
| `401` | `AIHUB.XXXX0002` | HMAC 验签失败、调用方不在白名单或时间戳超窗（±300s） |
| `409` | `AIHUB.XXXX0005` | 同 `(item_id, item_version)` 存在正在 `CHECKING` 中的任务（`MANUAL_RESCAN` 冲突或并发唯一索引冲突） |
| `409` | `AIHUB.XXXX0006` | `MANUAL_RESCAN` 校验不通过：该版本无历史任务或最新任务非 `FAILED` 状态 |
| `429` | `AIHUB.XXXX0004` | 触发提交接口流控阈值（默认 5 TPS） |
| `500` | `AIHUB.XXXX0500` | 检测服务内部错误（如数据库写入失败） |

---

### 4.2 API-06：扫描完成回调通知（检测服务 → 平台）

- **URI**：`POST /internal/v1/scan-tasks/{task_id}/completion`
- **功能**：检测服务将任务终态（`SUCCESS` 或 `FAILED`）写入 `t_ai_item_scan_task` 后，通知平台读取数据库并按版本状态推进。
- **幂等规则**：回调仅通知不传结果；平台读取共享库，以 `t_ai_item_version.scan_task_id = task_id` 且 `security_scan_status = CHECKING` 执行条件更新（`AUDITING` 版本同步推进在途 `WAIT_CHECK` 申请；`PUBLISHED` 版本仅更新安全状态并重算 `safety_flag`）。重复回调、过期回调或已被对账任务处理的回调均幂等返回 `200 OK`。

#### 请求头

见 1.4 节必填请求头（`X-AIHub-Caller = aihub-skill-audit`）。

#### Path 参数

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `task_id` | String | 是 | 1–64 字符 | 已完成的扫描任务 ID（对应 `t_ai_item_scan_task.id`） |

#### 请求体

空 JSON 对象 `{}`（须参与 HMAC 原始 Body 摘要计算）。

#### 成功响应（HTTP `200 OK`）

```json
{}
```

#### 错误码

| HTTP 状态码 | `error_code` | 说明 |
|---|---|---|
| `400` | `AIHUB.00015101` | `task_id` 参数格式非法 |
| `401` | `AIHUB.00015102` | HMAC 验签失败、调用方不在白名单或时间戳超窗（±300s） |
| `404` | `AIHUB.00015103` | `t_ai_item_scan_task` 中不存在该 `task_id` |
| `429` | `AIHUB.00015104` | 触发回调接口流控阈值（默认 20 TPS） |
| `500` | `AIHUB.00010500` | 平台数据库事务执行异常（检测服务按指数退避重试 3 次） |

---

### 4.3 API-07：回写运营人工审核结论（平台 → 检测服务）

- **URI**：`POST /internal/v1/scans/{task_id}/audit-conclusions`
- **功能**：平台在 `AuditAssetExecutor` 运营审核事务提交后（`afterCommit`），将人工最终裁决回写至检测服务落库，供安全运营离线分析误报与规则增强；**仅记录审计字段，不修改扫描结论、不触发重扫、不影响检测规则**。
- **幂等规则**：允许同任务重复提交，按最后一次有效回写覆盖更新 `manual_review*` 字段并返回 `200 OK`。

#### 请求头

见 1.4 节必填请求头（`X-AIHub-Caller = aihub-assetservice`）。

#### Path 参数

| 参数名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `task_id` | String | 是 | 1–64 字符 | 扫描任务 ID（取自 `t_ai_item_version.scan_task_id`） |

#### 请求体（JSON）

| 字段名 | 类型 | 必填 | 约束 | 说明 |
|---|---|---|---|---|
| `verdict` | String | 是 | 枚举：`PASS` / `CONFIRM_RISK` | 人工审核结论映射：`APPROVED → PASS`，`REJECTED → CONFIRM_RISK` |
| `reviewer` | String | 是 | 1–64 字符，非空白 | 运营审核人标识 |
| `comment` | String | 否 | 最长 1024 字符 | 运营审核意见/驳回原因 |
| `reviewed_at` | String | 否 | ISO 8601 UTC 时间 | 审核完成时间；不传时取检测服务接收时间 |

#### 请求示例

```json
{
  "verdict": "PASS",
  "reviewer": "op_zhangsan",
  "comment": "已人工核验脚本逻辑，确认属于正常能力，允许上架。",
  "reviewed_at": "2026-12-03T09:30:00Z"
}
```

#### 成功响应（HTTP `200 OK`）

| 字段名 | 类型 | 必含 | 说明 |
|---|---|---|---|
| `id` | String | 是 | 扫描任务 ID |
| `manual_review` | String | 是 | 回写后的审核结论：`PASS` / `CONFIRM_RISK` |
| `manual_reviewer` | String | 是 | 审核人 |
| `manual_reviewed_at` | String | 是 | 审核时间（ISO 8601 UTC） |

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "manual_review": "PASS",
  "manual_reviewer": "op_zhangsan",
  "manual_reviewed_at": "2026-12-03T09:30:00Z"
}
```

#### 错误码

| HTTP 状态码 | `error_code` | 说明 |
|---|---|---|
| `400` | `AIHUB.XXXX0001` | `verdict` 非法、`reviewer` 为空或 `comment` 超长 |
| `401` | `AIHUB.XXXX0002` | HMAC 验签失败、调用方不在白名单或时间戳超窗（±300s） |
| `404` | `AIHUB.XXXX0003` | 指定 `task_id` 不存在 |
| `429` | `AIHUB.XXXX0004` | 触发流控阈值（默认 20 TPS） |
| `500` | `AIHUB.XXXX0500` | 检测服务内部错误 |

---

### 4.4 API-08：检测服务健康检查（内部运维）

- **URI**：`GET /health`
- **鉴权**：无（仅内网探针与运维可达）
- **成功响应（HTTP `200 OK`）**：

```json
{
  "status": "UP",
  "cli_ready": true,
  "db_ready": true,
  "active_tasks": 2,
  "queued_tasks": 0
}
```

服务或依赖不可用时返回 `503 Service Unavailable`。

---

## 附录：既有接口增量字段变更清单（供联调与评审参考）

> 以下既有接口保持原 URL 与向后兼容，仅增加可选响应字段或筛选条件。

| 既有接口 | 变更位置 | 新增字段 / 变更说明 |
|---|---|---|
| `GET /api/aihub-openapi-auth/global/rest/aihubservice/v1/items/me/{item_id}` | `item.item_repo.version[]` | 新增 `security_scan_status`（`CHECKING` / `NO_RISK` / `SUSPECTED_RISK` / `HIGH_RISK` / `FAILED` / `null`）、`security_score`（`0–100` / `null`） |
| `GET /api/aihub-openapi-auth/global/rest/aihubservice/v1/items/user/{item_id}`<br>`GET /api/aihub-openapi-guest/global/rest/aihubservice/v1/items/guest/{item_id}` | `item.item_basic`<br>`item.item_repo.version[]` | `item_basic` 新增 `safety_flag`（Boolean）；<br>`version[]` 新增 `security_scan_status`（仅 `NO_RISK` / `SUSPECTED_RISK` / `null`，`CHECKING`/`FAILED` 隐藏为 `null`）、`security_score`（无有效结论时为 `null`） |
| `POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/audit/list` | 请求筛选 & 列表项 | 支持按 `apply_status` 区分「待扫描（`WAIT_CHECK`）」与「可审核（`WAIT_APPROVE`）」页签；列表项新增 `security_scan_status`、`security_score` |
| `GET /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item-id}/audit/detail` | 审核详情响应体 | 新增安全扫描摘要对象 `security_scan`：`{scan_task_id, security_scan_status, security_score, risk_counts}`（完整报告经 API-03 按需加载，失败任务经 API-04 触发重扫） |
