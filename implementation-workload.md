# Skill 安全检测分工清单

| 角色 | 建议人数 | 合计人天 |
|---|---:|---:|
| 前端 | 1 | 8 |
| 资产平台 | 2 | 27 |
| 安全检测服务 | 1 | 20 |
| **研发合计** | **4** | **55** |

## 前端

1. 在发布流程和版本历史中展示扫描状态、系统驳回原因，在资产详情展示安全标识。 [第 489–492 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L489-L492)
2. 按用户身份和版本展示报告入口，支持在线查看和下载。 [第 459–474 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L459-L474)、[第 490–491 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L490-L491)
3. 在运营审核台增加「待扫描」「可审核」页签，展示风控结果、扫描评分和风险摘要。 [第 493 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L493)
4. 为运营提供失败任务重扫入口，提交后刷新版本状态。 [第 493 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L493)、[第 311–322 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L311-L322)

## 资产平台

1. 增加扫描开关、版本扫描状态、关联任务 ID 和资产安全标识字段。 [第 512–526 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L512-L526)
2. 在发布检查中提交扫描，同版本已有有效结论时复用，提交失败时重试并转人工审核。 [第 280–296 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L280-L296)
3. 接收完成回调并定时对账，将待审核的高风险版本自动驳回，对已上架的高风险版本告警。 [第 366–398 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L366-L398)
4. 提供运营重扫接口，校验失败任务资格，更新审核状态并记录操作。 [第 299–323 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L299-L323) 卢柱  3.1.4
5. 扩展用户详情、运营审核列表和详情接口，返回对应身份可见的扫描结果。 [第 539–541 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L539-L541) 卢柱 3.2.2 资产平台服务设计 -> 既有接口增量字段：
6. 校验报告访问权限，为游客、登录用户和运营签发临时链接并记录审计日志。 [第 459–474 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L459-L474)、[第 907 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L907)
7. 在人工审核后回写审核结论，按最新已发布版本更新安全标识，落实付费商用和跨云同步限制。 [第 436–453 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L436-L453) 卢柱 3.1.8 运营审核流程 A->>D: 通过时按最新已发布版本重算 、 3.1.9 安全标识与商用限制
8. 

## 安全检测服务

1. 接收扫描任务，校验重复提交与重扫资格，管理任务队列、并发、超时和重启恢复。 [第 550 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L550)、[第 558–569 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L558-L569)
2. 从资产桶拉取版本包，安全解包，调用现有 L1/L2 内核执行检测，处理执行失败重试。 [第 337–358 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L337-L358)
3. 汇总风险结论和评分，生成离线 HTML 报告，上传报告桶后将结构化结果和报告位置落库。 [第 591–593 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L591-L593)
4. 回调平台通知任务完成，接收并保存运营审核结论，完成服务间签名验签。 [第 763–766 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L763-L766)、[第 768–797 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L768-L797)
5. 部署检测服务，接入健康检查、监控告警和规则基线巡检。 [第 556 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L556)、[第 856–882 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L856-L882)、[第 901 行](https://github.com/lzyu/aihub-skillaudit/blob/54d79fe413da04ae0d0fe779a81bffa537aa3c0c/detailed-design.md?plain=1#L901)

估算包含研发自测与联调，按复用现有前端页面及扫描内核、存量版本暂不批量补扫计算。功能依据见[详细设计](detailed-design.md)。
