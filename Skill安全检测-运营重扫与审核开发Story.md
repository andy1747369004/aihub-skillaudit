# Story｜Skill 检测失败重扫、扫描摘要展示与人工审核结论回写

**评审稿 · 资产平台服务 · 代码基线 `3fc7fc74`**。运营人员可以对真正执行失败的 Skill 版本重新发起检测，区分正在扫描和可以审核的申请，并在原审核页面完成裁决。作者能看到自己各版本的扫描进度；使用者和游客仅看到可访问的已发布版本及允许公开的结论。

## 1. 交付范围与接口边界

已通读相邻工程的 [API 规范 v1.2](../aihub-skillaudit/api-spec.md)和[详细设计](../aihub-skillaudit/detailed-design.md)。以下行号对应 2026-12-03 评审稿。本 Story 交付资产平台侧的一条新增运营接口、五条查询的增量，以及一条既有审核命令的扩展。

| 需求来源 | 本期平台交付 | 依赖及职责分界 |
| --- | --- | --- |
| 详细设计 299–323 行，API-04 / API-05 | 校验重扫资格，调用检测服务，绑定新任务，登记运营操作 | API-05 由检测服务提供。平台只读共享任务表 |
| 详细设计 539–541 行，API 规范附录 | 作者、登录用户、游客三端详情；运营审核列表及详情。按访问方投影字段 | 前端沿用既有入口。报告链接 API-01/02/03 由附件 Story 交付 |
| 详细设计 436–448 行，API-07 | 复用人工审核，事务内重算安全标识，提交后异步回写裁决 | API-07 由检测服务受理并写任务表审计字段。首次自动送扫、API-06 回调和对账推进由发布检查 Story 交付 |

对外手动重扫位于 `assetservice`；内部出站客户端按详细设计放在 `common`。MCP 网关、检测引擎、报告渲染、商用及跨云限制有各自的交付范围。

## 2. 当前分支可以复用什么

| 代码事实 | 对开发的影响 |
| --- | --- |
| `ManagerApiDelegateImpl` 的审核列表、详情、审批均使用 `@RoleAuthentication`。`auditItem` 将 `review_result=1/0` 转成 `APPROVED/REJECTED`，从 W3 会话取审核人。 | 复用运营 URL 权限和真实操作者。新增重扫 URL 要登记运营资源，既有审核沿用原权限。[管理面入口](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/adapter/web/delegate/ManagerApiDelegateImpl.java) · [运营鉴权设计](docs/design/authorization/operation-authorization.md) |
| `AuditItemListRequest.apply_status` 已是数组，枚举包含 `WAIT_CHECK` 和 `WAIT_APPROVE`。`findAuditPage` 先选每个资产的最新申请，再组合筛选和分页。 | 两个页签可直接传单元素数组。开发量在扫描字段取数与回归，无须再造筛选参数。[管理面契约](assetservice/src/main/openapi/assetservice.yaml) · [查询 SQL](assetservice/src/main/resources/mapper/asset-query-mapper.xml) |
| 作者详情读申请和四种状态的版本。游客详情读正式资产和 `PUBLISHED` 版本；登录用户详情复用 `executeForVendor`，再补充个人状态。管理面审核详情以选中的 `apply_id` 读取 SCAS。 | 分别扩展作者、消费者和运营的返回模型。先执行原可见性逻辑，再附加扫描信息。[作者及运营查询](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/executor/query/AssetDetailQueryExecutor.java) · [消费者查询 SQL](assetservice/src/main/resources/mapper/openapi-guest-item-detail-mapper.xml) |
| 首次发布通过前可能尚无 `t_ai_item` 行。`AuditAssetExecutor` 按申请、正式资产顺序加锁，`SkillVersionAuditService` 区分首次发布、新版本和当前已发布版本的资料修改。 | 重扫时允许从在途申请识别首次发布的 Skill。回写必须锁定本次裁决所对应的版本，不能从资产下任取最近一次扫描。[审核事务](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/executor/command/AuditAssetExecutor.java) · [版本审核](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/service/SkillVersionAuditService.java) |
| 本次检索的主源码、契约及主 DDL 未见 `skill_security_scan_switch`、`security_scan_status`、`scan_task_id`、`safety_flag` 或 `SkillScanClient`。现有风控完成执行器会把成功处理的 `WAIT_CHECK` 推到 `WAIT_APPROVE`。 | 上述扫描基础能力属于新增或并行依赖。重扫开放前必须接入调度跳过和完成推进，否则下一轮调度可能提前放行。[现有推进执行器](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/executor/command/CompletePublishApplicationCheckExecutor.java) · [平台表定义](assetservice/src/main/resources/db/schema.sql) |

## 3. API-04 管理面手动重扫

**请求** `POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/{item_id}/security-rescan`。建议 `operationId=rescanSkillVersion`，归入 `assetservice.yaml` 的 Manager。`item_id` 必填、非空白、长度 1–64。JSON 请求体的业务参数为必填 `version`，长度 1–64，由三段无前导零的非负整数组成，如 `1.2.0`。使用该接口的 64 字符规则；仓内 `SkillVersionNumber.fromRequest` 是其他写接口的 32 字符规则。错误消息按 `X-Language` 选择中英文，默认中文。[版本类型](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/domain/model/SkillVersionNumber.java)

~~~http
POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/skill-001/security-rescan
Content-Type: application/json
X-Auth-Token: <运营凭证>

{"version":"1.2.0"}
~~~

成功为 HTTP `202 Accepted`，契约根对象是 `{"task_id":"660e8400-e29b-41d4-a716-446655440001","security_scan_status":"CHECKING"}`。只有本地绑定任务及业务操作记录已提交才能返回成功。运营页面可据此刷新版本或页签；HTTP 响应不等待扫描结束。

### 3.1 判定、外呼与落库顺序

1. **鉴权与读快照。** 先校验运营会话及此 URL 权限，读取 `t_ui_feature_switch.feature = 'skill_security_scan_switch'`，缺失、NULL 或 false 均按关闭处理。按 `item_id + version` 找版本并确定资产类型为 `skills`。首次发布用该版本关联的有效申请，已发布版本用正式资产。记录目标版本业务状态、旧任务 ID；待审分支同时记录申请 ID、版本号和修改时间。
2. **判断失败来源。** `AUDITING` 要求同资产、同版本的在途申请正处于 `WAIT_APPROVE`；`PUBLISHED` 分支不要求存在待审申请。两者均要求版本扫描状态为 `FAILED`、旧 `scan_task_id` 非空，且它指向**该资产该版本最新的、真实执行状态为 `FAILED` 的任务**。按任务所属资产、版本、ID 校验。最新任务按创建时间取，双方需使用相同的同时间排序约定。首次提交失败且没有任务记录时，仍走人工审核兜底或由作者重新提交。对账超时但任务仍在运行、以及已得有效结论的版本均不具备重扫资格。
3. **事务外提交 API-05。** 调用 `POST /internal/v1/scans`，发送 `trigger_source=MANUAL_RESCAN`、`item_type=skills`、`item_id`、`item_name`、`item_version`、`package.{region,bucket,object_key}`。名称取待审申请或正式资产快照，包取发布申请为该版本准备的 ZIP；版本目录去掉末尾 `/` 后，同级 `.zip` 才是对象键。区域从该版本及对应仓库登记解析，兼容版本行 `region` 可空的既有数据，避免错误选取另一仓库。运营请求不接收自报包地址。检测服务再次检查同版本无 `CHECKING` 且最新任务失败；以 API-05 返回的 `202 {id,status:"CHECKING"}` 中的 `id` 作为新任务 ID。[现有 ZIP 生成逻辑](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/service/SkillArchiveWriter.java)
4. **一个短事务绑定任务。** 沿用已有写路径的锁顺序；待审分支先锁定原申请。按下表执行条件更新并检查影响行数，再写一条 `t_operation_record`。任一条件更新未命中或业务日志写入失败，整个本地事务回滚。外呼后仍按**最初分支、旧任务 ID 和快照**更新；此时检测服务已创建新任务，不能再次要求旧任务仍是最新任务。

| 初始分支 | 申请的条件写 | 版本的条件写 | 可见结果 |
| --- | --- | --- | --- |
| `AUDITING` | 限原 `apply_id + item_id + version + WAIT_APPROVE` 及快照，更新为 `WAIT_CHECK` | 限 `item_id + version + AUDITING + FAILED + 旧任务ID`，改扫描态为 `CHECKING`，绑定新 ID，保留 `AUDITING` | 移回待扫描页签，当前申请暂不可人工通过 |
| `PUBLISHED` | 无申请写入，即使该资产还有其他待审版本 | 限 `item_id + version + PUBLISHED + FAILED + 旧任务ID`，改扫描态为 `CHECKING`，绑定新 ID，保留 `PUBLISHED` | 正式版本继续可用；消费者看不到扫描中状态及分数 |

业务日志应能识别资产、目标版本、操作者、旧/新任务 ID 和状态变化。运营切面的请求审计和这条业务记录用途不同。仓内 `OperationRecordType` 没有专门的重扫类型，编码与展示名需与运营字典确认；不要用“审核通过”或“审核驳回”表示重扫。[操作记录类型](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/domain/model/OperationRecordType.java)

**竞争与回调。** 两人并发重扫时，API-05 的在途唯一性和平台条件写保证最多一次成功绑定。若下游已返回 202，但人工审核先提交，平台返回状态冲突，不能将已发布或已驳回版本重新拉回待审。完成回调/对账依据 `version.scan_task_id == task_id` 且 `security_scan_status == CHECKING` 推进；未绑定任务不改平台状态，已存在任务的过期回调幂等返回 200。若回调早于绑定，绑定成功后靠对账读取终态补推。调度器跳过扫描中的该申请；已发布版本补扫完成只更新版本安全信息、重算安全标识，高风险按关联 Story 告警交运营处理。

### 3.2 错误映射

| HTTP | 平台错误码 | 条件 |
| ---: | --- | --- |
| 400 | `AIHUB.00015001` / `AIHUB.00015002` / `AIHUB.00015006` | 分别对应版本号缺失或非法、目标非 Skill、开关关闭 |
| 401 / 403 | `AIHUB.00010177` / `AIHUB.00015007` | 运营身份无效 / 已登录但无重扫 URL 权限 |
| 404 | `AIHUB.00015004` | 找不到资产或指定版本 |
| 409 | `AIHUB.00015008` | 本地版本正在扫描，或 API-05 返回 409（含下游两类动态冲突） |
| 409 | `AIHUB.00015009` | 本地状态、失败来源、在途申请不满足资格；短事务发现审核已改变目标状态时按该冲突返回 |
| 502 | `AIHUB.00015010` | 检测服务不可达或 5xx。原失败状态、旧任务 ID、业务成功日志均保持原状 |

失败体使用 `{error_code,error_msg}`。API-04 的评审稿写了 `X-Auth-Token` 及 401；现有运营切面读取 W3 会话，并把未登录异常转成旧版 403。实施时复用已有可信身份，**仅对此新操作**适配 401/403、错误体和语言；联调确认网关 Token 与 W3 会话的实际衔接。API-05 的 429、协议性 400/401 或无效 202 响应不得绑定任务，API-04 对这些情况的外部错误码需评审定稿。手动重扫的外呼不套用自动发布“失败后退避重试一次”的规则，以免已建单但响应丢失时再建单。[既有运营切面](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/operation/auth/AuthorizationAspect.java)

## 4. 五条查询接口的增量

所有新增响应字段均为可选。保留各接口的原 URL、成功外壳、授权、分页与排序。状态和分数代表**当前版本所绑定的扫描轮次**；`FAILED` 是执行失败，评分 `0` 是有效结果，两者不能互相代替。

| 路由（省略现有网关前缀）及操作名 | JSON 位置与类型 | 返回规则 |
| --- | --- | --- |
| `GET /items/me/{item_id}` · `getOpenOwnerItemDetail` | `item.item_repo.version[].security_scan_status`（可空字符串）、`security_score`（可空整数，0–100） | 已授权作者查看自己所有可见版本。扫描态原样返回五种值或 null；未扫描、扫描中或失败时分数为 null。作者界面对失败不展示风险标签 |
| `GET /items/user/{item_id}`、`GET /items/guest/{item_id}` · `getOpenApiUserItemDetail`、`getOpenApiGuestItemDetail` | `item.item_basic.safety_flag`（布尔）；`item.item_repo.version[]` 增加同名扫描态和分数 | 沿用正式资产访问规则，只返回 `PUBLISHED` 版本。仅 `NO_RISK/SUSPECTED_RISK` 可对外展示状态及有效分数。NULL、`CHECKING`、`FAILED`、已上架补扫出的 `HIGH_RISK`，对两端均投影为 null/null；运营仍见真实结果 |
| `POST /item/audit/list` · `listAuditItems` | 请求 `apply_status:["WAIT_CHECK"]` 或 `["WAIT_APPROVE"]`；建议将 `security_scan_status`、`security_score` 加在 `data.items[]` 的列表项上 | 不传、null、空数组保持原筛选。先选资产的最新申请，再用**该申请版本**取摘要。总数与分页口径不变；保留无任务、非 Skill 和历史申请的原有列表行为 |
| `GET /item/{item-id}/audit/detail` · `getAuditItemDetail` | 建议 `data.item.security_scan` = `{scan_task_id,security_scan_status,security_score,risk_counts}` | 仅对选中的 Skill 申请版本提供摘要。已绑定但失败时可见任务 ID，评分和计数为 null；有效计数为四个非负整数 `CRITICAL/HIGH/MEDIUM/LOW`。原 `item_risk.risk_results` 继续表示 SCAS |

**查询落点。** `OwnerItemRepoVersion` 与 `OpenApiDetailRepoVersion` 分别服务不同访问方；用户和游客共用 `OpenApiGuestDetailBasic`。扩展 SQL 投影、仓储返回类型、应用 DTO 及三个详情组装器，避免在共享 DTO 上先隐藏字段而导致运营或作者也读不到。运营列表扩展 `AuditQueryListItem`，详情扩展 `AuditQueryDetailItem` 和 `AuditAssetDetailResult`。非 Skill 响应沿用已有字段省略习惯；旧 Skill 的 `safety_flag` 为 false，版本无任务时新状态和分数可空。`HIGH_RISK` 的消费端处理依据 API 规范附录的对外值域。[作者契约](assetservice/src/main/openapi/items.yaml) · [用户及游客契约](assetservice/src/main/openapi/aihub-openapi.yaml) · [审核详情组装器](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/adapter/web/AssetDetailResponseAssembler.java)

**数据库取数。** 版本表持有 `security_scan_status` 和 `scan_task_id`，分数与 `risk_counts` 只从任务表取。以版本绑定的任务 ID 左连接，校验任务所属资产和版本；仅在该轮已有有效结论且任务成功时投影结果。避免超时降级后迟到的成功把旧分数暴露给调用方。运营详情只增摘要，不查完整 `report` JSON 或返回 OBS 地址。列表采用一对一连接或当前页批量取数，避免逐行查任务、按资产连接全部任务造成条数膨胀。[版本查询](assetservice/src/main/resources/mapper/asset-version-mapper.xml) · [审核列表 SQL](assetservice/src/main/resources/mapper/asset-query-mapper.xml)

## 5. 人工审核、标识与 API-07

1. **锁定本次审核对象。** 复用既有运营接口与授权，不新增 IAM Action。继续从 `POST /api/aigallery-web-manager/global/rest/aigalleryservice/v1/item/audit` 进入 `AuditAssetExecutor.execute`。在原事务内取得本次人工审核对应的版本和 `scan_task_id`。首次发布按本次申请定位，新增版本按锁定的审核目标定位，当前已发布版本的资料修改沿用原版本分类。核对与审批实际作用的版本一致，避免把旧版本的人工结论写到新任务。
2. **通过时刷新安全标识。** 保持原申请、正式资产、版本、操作记录及商品等写入。Skill 审核通过时在正式资产行和版本发布变更落库后、同一事务提交前，从 `PUBLISHED` 中按版本号三段数值选最大者。其 `security_scan_status = NO_RISK` 才写 `t_ai_item.safety_flag=true`；无已发布版本或其他状态均为 false。以数据库最终版本集合为准，`1.10.0` 排在 `1.9.0` 前面。对账/回调重算复用同一规则并协调正式资产行锁；旧版本随后补扫不能覆盖最新版本的标识。人工驳回保留原正式资产标识及原有同版本修改行为。
3. **捕获不可变审核快照。** 同一事务内准备本次 `task_id`、`item_id`、`version`、`apply_id`、真实 W3 审核人、审核理由和原 `reviewTime`（UTC）。`APPROVED → PASS`；`REJECTED → CONFIRM_RISK`。请求体用 `verdict` 传映射值，用 `reviewer` 传 1–64 字符非空白审核人，用 `comment` 传原审核理由（最长 1024 字符），用 `reviewed_at` 传原审核时间（ISO 8601 UTC）。没有任务 ID 的存量版本或关闭开关后未经扫描的版本，正常完成原审核并跳过回写。非 Skill、自动驳回不生成“人工”回写。
4. **提交后异步送达。** 在事务同步的 `afterCommit` 中把快照投递给异步执行器，工作线程调用 `POST /internal/v1/scans/{task_id}/audit-conclusions`。该方法返回 `200`，响应含 `id,manual_review,manual_reviewer,manual_reviewed_at`。同步回调本身不执行 HTTP；回滚时不投递，投递拒绝或远端失败时发可关联告警，原审核响应与既有提交后邮件独立。工作线程不读取请求会话，也不按届时的最新版本替换任务 ID。[审核实现](assetservice/src/main/java/com/huawei/aigallery/assetservice/asset/app/executor/command/AuditAssetExecutor.java) · [现有提交后通知测试](assetservice/src/test/java/com/huawei/aigallery/assetservice/asset/app/executor/command/AssetReviewNotificationTest.java)

API-07 允许同一任务多次回写，最后一次有效请求覆盖 `manual_review*`。回写只供离线审计。失败日志保留 `task_id/item_id/version/apply_id`、裁决时间与失败类别，结合 `t_operation_record` 的审核人、结果、理由、时间人工对账；旧审核记录的 `additional` 已用于附件 URL，保留原语义。补录前核对该任务**最后一次有效人工裁决**；不能根据资产当前绑定的任务猜测历史目标。此方案按设计提供尽力送达及离线补录，进程在提交后、投递前退出也要纳入对账；若现有记录不能唯一还原当时的任务，评审时确定持久保存审核记录与任务 ID 关联的方式。

## 6. 数据与服务间契约

| 对象 | 交付约定 |
| --- | --- |
| `t_ai_item_version` | 增加可空 `security_scan_status VARCHAR(16)`、`scan_task_id VARCHAR(64)`。扫描态约束为 `CHECKING/FAILED/NO_RISK/SUSPECTED_RISK/HIGH_RISK`。版本主键仍为 `(item_id,version)`；共用基础迁移提供扫描中部分索引 |
| `t_ai_item`、`t_ui_feature_switch` | `safety_flag BOOLEAN NOT NULL DEFAULT FALSE`；按现有 `feature,feature_switch` 列登记开关，初始关闭。历史版本保留 NULL 扫描态，迁移不制造任务或历史结论 |
| `t_ai_item_scan_task` | 检测服务独占写，平台账号仅授 `SELECT`。重扫读 `id,item_type,item_id,item_version,status,gmt_create`，展示读 `security_score,risk_counts` 等摘要。该表没有 `apply_id`；平台经申请的 `item_id + version` 和版本的 `scan_task_id` 关联 |
| 演进与测试 | 与发布检查 Story 约定同一套 DDL、枚举和客户端，只交付一次。同步主 schema、`db/upgrade/` 及 H2 夹具；测试可预置共享任务表。真实 PostgreSQL 验证 JSONB、条件更新和并发锁行为 |

**出站认证。** `common.SkillScanClient` 为两条内部调用复用 `RemoteClientFactory`、连接池和 `RequestSigner` 扩展点。当前 `HmacSha256Signer` 使用另一套请求头和待签名串，需按 API 规范 `1.4` 实现专用签名器。使用平台→检测服务方向的密钥（CCMS/环境注入），`X-AIHub-Caller=aihub-assetservice`，携带 `Key-Id`、毫秒时间戳、Nonce 和 Signature（均使用 `X-AIHub-` 前缀）。将大写方法、无查询串的路径、时间戳、Caller、Nonce、实际发送字节的 SHA-256 小写十六进制摘要用 LF 连接，取 HMAC-SHA256 的 Base64。时间窗 ±5 分钟；请求只序列化一次。日志不输出密钥、签名或审核理由全文。[内部 API 规范](../aihub-skillaudit/api-spec.md) · [公共 HTTP 工厂](common/src/main/java/com/huawei/aigallery/common/http/RemoteClientFactory.java) · [已有签名实现](common/src/main/java/com/huawei/aigallery/common/http/HmacSha256Signer.java)

## 7. 开发顺序与验收

1. **对齐依赖和契约。** 与检测服务和发布检查 Story 确认共享表、API-05/07、调度互斥及 API-06 对账边界。先改三个现有 OpenAPI YAML，运行 `.\mvnw.cmd -B -ntp generate-sources`；标准模板生成代码保留在 `target/`。
2. **数据与用例。** 增加按申请/版本精确读取的查询、只读任务摘要、条件更新和标识重算。新增 `RescanSkillVersionExecutor` 编排“读 → 远程 → 本地短事务”；事务通过受 Spring 代理的事务组件或 `TransactionTemplate` 生效。
3. **展示与裁决。** 接入五个查询映射、`AuditAssetExecutor` 的事务内标识重算和提交后异步回写，与业务代码同步实现下表用例。新增方法含中文职责注释；Java 规则按实际调用链自检。
4. **部署顺序。** 先部署共享库迁移及只读授权，再部署检测服务、平台查询/写入、发布调度与回调对账，最后配置管理面 URL 权限并开放开关。关闭开关后拒绝新的手动重扫，已绑定任务仍由完成/对账流程处理。

下表是**待执行**的验收标准。应用层用 JUnit 5、Mockito 验证外部调用和状态分支；HTTP 契约用 MockMvc，事务/SQL 用隔离的 Spring TestContext、H2 或专项 PostgreSQL。关键并发场景用两个事务的可控交错验证。[开发者测试约定](docs/guides/development-conventions.md)

| 编号 | Given / When | Then |
| --- | --- | --- |
| R1 | 首次发布无正式资产；目标 `AUDITING`、申请 `WAIT_APPROVE`、版本及关联最新任务均失败。运营重扫，下游返回新 ID | HTTP 202，包和版本正确；申请退回 `WAIT_CHECK`，目标版本绑定新 ID，业务日志一条；人工审核不能通过这次申请 |
| R2 | `PUBLISHED` 版本满足失败条件，同资产另有待审版本；运营重扫 | HTTP 202，仅目标版本扫描字段变化；正式版本仍可访问，其他版本和所有申请状态不变 |
| R3 | 分别给定开关缺失/关、未登录、缺权限、非 Skill、资产或版本不存在、缺版本、`01.2.3`、长度 64/65 | 按第 3.2 节返回对应错误；合法 64 字符版本通过格式校验，65 字符被拒；前置拒绝均无 API-05 调用和状态写入 |
| R4 | 版本扫描中、已有三种有效结论、草稿/被驳回、无任务 ID、绑定其他版本/非最新、任务仍在运行但平台已超时降级 | 在途返回 15008，其余资格冲突 15009；保留旧状态。首次提交失败且无行不能通过该入口补扫 |
| R5 | API-05 返回 409、5xx 或超时；或两位运营并发 | 正确返回 409/502，不误报 202；最多一个新任务被平台绑定，不覆盖他人的绑定 |
| R6 | 下游 202 后另一人审核先提交，或本地写业务日志失败；新任务随后回调 | 前者返回 409，后者按系统错误处理；本地无半成功。未绑定回调幂等忽略。另测回调早于成功绑定时可由对账补进 |
| Q1 | 同一 Skill 有草稿、待审、已发布、已驳回版本及另一资产的数据；分别访问作者、登录用户、游客详情 | 作者按原归属见全部授权版本及真实扫描态；消费两端只见可访问的已发布版本，其他资产和非公开任务信息不串出 |
| Q2 | 对已发布版本分别预置 NULL、`CHECKING`、`FAILED`、`HIGH_RISK`、`NO_RISK`、`SUSPECTED_RISK`，另测有效分数 0 和 100 | 消费端前四种为 null/null，后两种显示真实值；作者/运营按真实状态展示；存量 Skill 标识 false，非 Skill 原契约可继续反序列化 |
| Q3 | 同一资产有多次申请/任务，最新申请分别落在两个页签；按单元素数组、空数组和既有组合条件翻页 | 页签、排序、总数正确，摘要只属于选中的申请版本。详情并列返回 SCAS 和扫描摘要；任务缺失或失败时不伪造风险计数 |
| A1 | Skill 审核通过，含 `1.9.0` 和 `1.10.0`，分别令最新已发布版本无风险/疑似/高风险/失败/NULL | 以数值最大已发布版本判定，只有无风险点亮标识。覆盖首次发布、新版本和同版本资料修改；旧版本补扫不会覆盖结果 |
| A2 | 有任务 ID 的申请分别通过、驳回；模拟慢 API-07、429、5xx 和异步投递拒绝 | 仅提交后发送正确任务、`PASS/CONFIRM_RISK`、真实审核人、原理由和 UTC 时间；慢响应不阻塞审核，失败可关联告警，已提交裁决及邮件流程正常 |
| A3 | 审核事务回滚、没有任务 ID、非 Skill、系统自动驳回；同一任务补录人工结论 | 前四种不发 API-07，回滚时标识与审核一起回滚；补录只更新检测服务审计字段，不修改检测结论或再次发起扫描 |
| I1 | 使用固定原始 JSON（含中文理由）联调 API-05/07，另测错误签名和过期时间戳 | 双方对同一字节串验签；非法签名/过期请求被下游拒绝；平台无任务表写权限亦能完成所有平台操作 |

**betaM 交付证据。** 使用两份 Skill 样本（首发待审执行失败、已发布执行失败），通过实际运营网关跑 R1/R2、真实三端身份跑 Q1/Q2、真实人工审核跑 A1/A2。记录脱敏请求、HTTP 状态及业务码、申请/版本/任务前后快照、回写审计字段与告警关联 ID。仓内运行受影响用例及 `.\mvnw.cmd -B -ntp clean verify`；H2、Mock 和 betaM 的结果分别记录。

## 8. 评审需定稿的事项

- **网关与错误契约。** 按 API 规范以 202 根对象和失败双字段实现；确认旧管理网关是否额外包壳、实际运营身份传递、对未列出的下游错误的映射。`000150xx` 为评审稿号段，`00010177` 已用于现有 IAM5 错误，需在当前操作的响应上下文中适配，避免改变其他路由。
- **字段位置与日志字典。** 建议列表放 `data.items[].security_scan_status/security_score`、详情放 `data.item.security_scan`，由前后端在 YAML 定稿；确认重扫操作类型和离线补录所需的历史任务关联。现有审核记录的附件 URL 仍须原样可读。
- **依赖交接。** 确认共享 DDL 交付方、历史版本可空区域的权威来源、同时间任务排序、历史非三段版本参与“最新已发布”的兼容口径，以及 API-05/07 的真实服务码和联调环境。这些差异不应通过推断任务、填充零分或修改既有版本号来掩盖。
