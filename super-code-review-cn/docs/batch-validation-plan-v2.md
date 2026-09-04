# Batch Validation Plan v2

> 基于 qiye-service-platform 最近 1000 次非 merge 提交分析，为 super-code-review-cn skill 挑选 30 组验证批次。
> 生成日期: 2026-04-22

## 1. 分析摘要

### 数据源
- 仓库: `qiye-service-platform`
- 提交范围: 最近 1000 次非 merge 提交
- 命令: `git log -1000 --no-merges --format="COMMIT:%H|%s" --numstat`

### 规模分布
| 规模 | 数量 | 占比 |
|------|------|------|
| tiny | 592 | 59.2% |
| small | 124 | 12.4% |
| medium | 250 | 25.0% |
| large | 27 | 2.7% |
| huge | 7 | 0.7% |

### 类型分布
| 类型 | 数量 | 占比 |
|------|------|------|
| misc | 943 | 94.3% |
| feat | 23 | 2.3% |
| fix | 18 | 1.8% |
| test | 5 | 0.5% |
| docs | 4 | 0.4% |
| perf | 3 | 0.3% |
| chore | 2 | 0.2% |
| refactor | 2 | 0.2% |

### 文件类型分布
| 类型 | 数量 | 占比 |
|------|------|------|
| pure_java | 788 | 78.8% |
| mixed_with_java | 100 | 10.0% |
| pure_config | 60 | 6.0% |
| mixed_other | 40 | 4.0% |
| pure_doc | 6 | 0.6% |
| pure_test | 6 | 0.6% |

### 特殊标记统计
| 标记 | 数量 | 占比 |
|------|------|------|
| 并发相关 | 19 | 1.9% |
| 安全相关 | 151 | 15.1% |
| 性能相关 | 60 | 6.0% |
| 序列化相关 | 118 | 11.8% |
| 错误处理 | 182 | 18.2% |
| 大量删除 | 19 | 1.9% |
| 大量新增 | 38 | 3.8% |

### 关键发现
- 59.2% 的提交是 tiny 规模（1-2文件，<30行），FAST_MODE 触发频率会很高
- 94.3% 的提交没有标准前缀（misc），commit message 解析需要灵活处理中文描述
- 纯 Java 变更占 78.8%，纯配置占 6.0%，纯测试占 0.6%
- 安全相关提交占 15.1%，需要 security_related 模式覆盖
- 超大 diff (>30文件) 只有 7 个，是稀缺资源

## 2. 30 组批次清单

### Batch 1: 小 diff 纯 bugfix

| 属性 | 值 |
|------|------|
| 场景类型 | 小 diff 纯 bugfix |
| Source (前驱) | `3cac5256323273e6defc04d34220a4f623f2f53e` |
| Target (变更) | `1fa55f6e82526556b84c32661920473e9e2f9f08` |
| 提交信息 | bugfix: 修正解析操作人domain不一致时，回调账号错误隐藏bug |
| 文件数 | 1 |
| 变更行数 | +1/-0 (共 1) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- FAST_MODE 正确触发（3 agent）
- bug-detector 检测回调逻辑错误
- 错误处理审查

**覆盖的设计决策:**
- 决策8-小diff快速通道
- 决策22-FAST_MODE agent调整

**变更文件:**
- `domainservice/src/main/java/com/netease/qiye/domainservice/util/OperatorUtils.java`

**执行命令:**
```
/super-code-review-cn 3cac5256323273e6defc04d34220a4f623f2f53e 1fa55f6e82526556b84c32661920473e9e2f9f08
```

### Batch 2: 小 diff 新功能

| 属性 | 值 |
|------|------|
| 场景类型 | 小 diff 新功能 |
| Source (前驱) | `5c3470bab46fdcd1ea0029e0020b4a15464b468c` |
| Target (变更) | `d68075c6ab9e04d80968c3b4ca4d3bc8d865b85a` |
| 提交信息 | feat: 登录规则成员数限制改为阿波罗动态配置 |
| 文件数 | 2 |
| 变更行数 | +10/-3 (共 13) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- FAST_MODE + change-summarizer 意图理解
- 配置动态化相关风险

**覆盖的设计决策:**
- 决策8-小diff快速通道
- 决策17-commit message利用

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/LoginRuleAction.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/config/MailConfig.java`

**执行命令:**
```
/super-code-review-cn 5c3470bab46fdcd1ea0029e0020b4a15464b468c d68075c6ab9e04d80968c3b4ca4d3bc8d865b85a
```

### Batch 3: 中 diff bugfix (缓存+集群)

| 属性 | 值 |
|------|------|
| 场景类型 | 中 diff bugfix (缓存+集群) |
| Source (前驱) | `fed46eead695a4f5531a69ec4c67c326d996bb74` |
| Target (变更) | `bc551a683113cad6024d016f646661625e255b7d` |
| 提交信息 | fix(cache): 修复getMailAccountById方法缓存key在集群环境下不唯一问题 |
| 文件数 | 3 |
| 变更行数 | +12/-2 (共 14) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 多 agent 协作
- 缓存 key 集群问题影响范围
- impact-analyzer 全仓库搜索缓存引用
- logic-simulator 状态模拟

**覆盖的设计决策:**
- 决策6-impact-analyzer全仓库搜索
- 决策16-交叉验证
- 决策23-强制验证规则

**变更文件:**
- `qiyecommon/src/main/java/com/netease/qiye/commons/common/consts/cache/MethodCacheConsts.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/AccountService.java`
- `qiyemail/src/main/java/com/netease/qiye/org/cache/AccountCacheManager.java`

**执行命令:**
```
/super-code-review-cn fed46eead695a4f5531a69ec4c67c326d996bb74 bc551a683113cad6024d016f646661625e255b7d
```

### Batch 4: 中 diff 重构 (枚举+安全)

| 属性 | 值 |
|------|------|
| 场景类型 | 中 diff 重构 (枚举+安全) |
| Source (前驱) | `db8b00280236f6e3b97e35545e17b9ef5a7c3812` |
| Target (变更) | `8503e40f2ce259bbdb92063db4fc779e2c504abb` |
| 提交信息 | refactor: 重构系统类型枚举和域名校验，修复SafeList解析安全问题 |
| 文件数 | 6 |
| 变更行数 | +557/-79 (共 636) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- type-design-reviewer
- compliance-auditor

**验证重点:**
- type-design-reviewer 触发（枚举重构）
- SafeList 解析安全问题
- impact-analyzer 影响范围

**覆盖的设计决策:**
- 决策11-type-design-reviewer
- 决策8-SafeList安全
- 决策16-交叉验证

**变更文件:**
- `qiyecommon/pom.xml`
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/mail/MailAccount.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/utils/helper/SafeListValidator.java`
- `qiyecommon/src/test/java/com/netease/qiye/commons/utils/helper/SafeListValidatorBoundaryTest.java`
- `qiyecommon/src/test/java/com/netease/qiye/commons/utils/helper/SafeListValidatorTest.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/EmaillistService.java`

**执行命令:**
```
/super-code-review-cn db8b00280236f6e3b97e35545e17b9ef5a7c3812 8503e40f2ce259bbdb92063db4fc779e2c504abb
```

### Batch 5: 超大 diff (106文件)

| 属性 | 值 |
|------|------|
| 场景类型 | 超大 diff (106文件) |
| Source (前驱) | `68bf78409f0a6cd6e9918797184490864f5ae28f` |
| Target (变更) | `cb56eebf6ff3d7057f66a206cfe637c0c9259915` |
| 提交信息 | 管理平台集成测试开发 |
| 文件数 | 106 |
| 变更行数 | +10873/-1239 (共 12112) |
| 规模 | huge |
| 预期 CHANGE_TYPE | `test_only` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- test-coverage-analyst
- bug-detector

**验证重点:**
- chunked/per-file 模式触发
- token 预算估算
- Tier 分级正确处理

**覆盖的设计决策:**
- 决策19-Token预算化
- 决策12-文件分级过滤

**变更文件:**
- `.claude/skills/qiyeadmin-integration-test/SKILL.md`
- `.claude/skills/qiyeadmin-integration-test/data-templates.md`
- `.claude/skills/qiyeadmin-integration-test/dependency-analysis.md`
- `.claude/skills/qiyeadmin-integration-test/mock-techniques.md`
- `.claude/skills/qiyeadmin-integration-test/reference.md`
- `.claude/skills/qiyeadmin-integration-test/troubleshooting.md`
- `.cursor/skills/qiyeadmin-integration-test/SKILL.md`
- `.cursor/skills/qiyeadmin-integration-test/dependency-analysis.md`
- `CLAUDE.md`
- `"qiyeadmin/src/test/doc/Action\345\261\202\351\233\206\346\210\220\346\265\213\350\257\225\345\274\200\345\217\221\350\277\233\345\272\246\350\241\250.md"`
- ... 共 106 个文件

**执行命令:**
```
/super-code-review-cn 68bf78409f0a6cd6e9918797184490864f5ae28f cb56eebf6ff3d7057f66a206cfe637c0c9259915
```

### Batch 6: 纯测试变更 (test_only)

| 属性 | 值 |
|------|------|
| 场景类型 | 纯测试变更 (test_only) |
| Source (前驱) | `9db55997931369a5c6eb0282f288c5f6ff598dc2` |
| Target (变更) | `163268605b8bc5661ad04f66c1545d3c8d3dc4bb` |
| 提交信息 | test: 为 AccountActionTest 和 DomainManageActionTest 写操作补充 D7 DB 验证断言（全量 727 tests 通过） |
| 文件数 | 3 |
| 变更行数 | +39/-24 (共 63) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `test_only` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- test-coverage-analyst

**验证重点:**
- test_only 模式 2 agent 子集
- test-coverage-analyst 评估断言质量

**覆盖的设计决策:**
- 决策13-变更类型感知
- 决策22-test_only模式2 agent

**变更文件:**
- `qiyeadmin/openspec/changes/fix-integration-test-coverage/tasks.md`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/AccountActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/DomainManageActionTest.java`

**执行命令:**
```
/super-code-review-cn 9db55997931369a5c6eb0282f288c5f6ff598dc2 163268605b8bc5661ad04f66c1545d3c8d3dc4bb
```

### Batch 7: 纯配置变更 (config_only)

| 属性 | 值 |
|------|------|
| 场景类型 | 纯配置变更 (config_only) |
| Source (前驱) | `2d1a26b8bbf38a8dc03fd4e0e30fd3bb84c2d922` |
| Target (变更) | `7ec6ed349176f2c22baf068e4c88c8f939439da4` |
| 提交信息 | 优化集成测试日志输出：压制框架噪音+添加树形测试结果报告 |
| 文件数 | 3 |
| 变更行数 | +48/-12 (共 60) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `config_only` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- compliance-auditor

**验证重点:**
- config_only 模式 2 agent 子集
- 配置变更风险评估

**覆盖的设计决策:**
- 决策13-变更类型感知
- 决策33-Tier3配置覆盖

**变更文件:**
- `qiyeadmin/pom.xml`
- `qiyeadmin/src/test/resources/application.yml`
- `qiyeadmin/src/test/resources/logback-test.xml`

**执行命令:**
```
/super-code-review-cn 2d1a26b8bbf38a8dc03fd4e0e30fd3bb84c2d922 7ec6ed349176f2c22baf068e4c88c8f939439da4
```

### Batch 8: 安全相关 (设备规则检查)

| 属性 | 值 |
|------|------|
| 场景类型 | 安全相关 (设备规则检查) |
| Source (前驱) | `208d0f072d664bd3d3f718bfb930a1ff94b37f94` |
| Target (变更) | `1bf7e43ebf71dadd8a55ecd0dc519a92905fcfed` |
| 提交信息 | feat: 实现安全设备规则检查接口checkAccRuleHit，支持设备规则匹配判断和app_no_match_deny分步踢下线功能 |
| 文件数 | 7 |
| 变更行数 | +346/-67 (共 413) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- logic-simulator
- error-handling-auditor
- compliance-auditor
- type-design-reviewer

**验证重点:**
- security_related 触发
- 设备管控规则绕过风险
- bug-detector 安全 pattern

**覆盖的设计决策:**
- 决策13-security_related
- 决策14-bug-patterns知识库
- 决策15-Scope-Aware

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/SecDeviceAction.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/bean/SecDeviceAccRuleCheckResult.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/api/qiyelogin/LoginApi.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/SecDeviceService.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/helper/KickOffHelper.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/SecDeviceInfoDao.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/SecDeviceInfoDao.xml`

**执行命令:**
```
/super-code-review-cn 208d0f072d664bd3d3f718bfb930a1ff94b37f94 1bf7e43ebf71dadd8a55ecd0dc519a92905fcfed
```

### Batch 9: 并发代码 (缓存key+集群)

| 属性 | 值 |
|------|------|
| 场景类型 | 并发代码 (缓存key+集群) |
| Source (前驱) | `a9efff857288da5a05be9509537fc0a5c9dafbb5` |
| Target (变更) | `57f3cb2ade294d8bd2f06cca6f91a0a5ffa3716b` |
| 提交信息 | misc: 去除混合部署场景下不必要的存在性检查逻辑，回滚修改新增方法层缓存key定义 |
| 文件数 | 4 |
| 变更行数 | +13/-66 (共 79) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- logic-simulator
- error-handling-auditor
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 缓存 key 集群一致性问题
- 混合部署场景影响
- logic-simulator 竞态分析

**覆盖的设计决策:**
- 决策30-并发感知FAST_MODE
- 决策31-diff-index并发标记

**变更文件:**
- `qiyecommon/src/main/java/com/netease/qiye/commons/common/consts/cache/MethodCacheConsts.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/AccountService.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/validate/MaillistCreateValidate.java`
- `qiyemail/src/main/java/com/netease/qiye/org/cache/AccountCacheManager.java`

**执行命令:**
```
/super-code-review-cn a9efff857288da5a05be9509537fc0a5c9dafbb5 57f3cb2ade294d8bd2f06cca6f91a0a5ffa3716b
```

### Batch 10: 性能优化 (接口性能)

| 属性 | 值 |
|------|------|
| 场景类型 | 性能优化 (接口性能) |
| Source (前驱) | `92272e3b037645d508bd428364c22c1a7bb582fa` |
| Target (变更) | `62a19108dc5371b060a4f0fbd9e309dcbbe03c5a` |
| 提交信息 | misc: 接口更新性能优化 |
| 文件数 | 2 |
| 变更行数 | +9/-6 (共 15) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- 性能问题量化验证规则6
- 性能优化引入的 bug 风险

**覆盖的设计决策:**
- 决策24-性能问题量化验证

**变更文件:**
- `domainservice/src/main/java/com/netease/qiye/domainservice/handler/MaillistHandler.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/EmaillistService.java`

**执行命令:**
```
/super-code-review-cn 92272e3b037645d508bd428364c22c1a7bb582fa 62a19108dc5371b060a4f0fbd9e309dcbbe03c5a
```

### Batch 11: 序列化变更 (JSON兼容)

| 属性 | 值 |
|------|------|
| 场景类型 | 序列化变更 (JSON兼容) |
| Source (前驱) | `cfb99d0424bed4938e12aa95411374ffefd1c215` |
| Target (变更) | `e940429f1ffe5fc687471c9cd29078e7effd9a75` |
| 提交信息 | fix: 修复通讯录规则关联表历史数据兼容问题 |
| 文件数 | 2 |
| 变更行数 | +36/-20 (共 56) |
| 规模 | small |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- type-design-reviewer 是否触发
- JSON 序列化兼容性问题
- 历史数据兼容处理

**覆盖的设计决策:**
- 决策11-type-design-reviewer

**变更文件:**
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/impl/AddressDaoImpl.java`
- `qiyeorg/src/main/resources/dao.properties`

**执行命令:**
```
/super-code-review-cn cfb99d0424bed4938e12aa95411374ffefd1c215 e940429f1ffe5fc687471c9cd29078e7effd9a75
```

### Batch 12: 错误处理 (兼容性处理)

| 属性 | 值 |
|------|------|
| 场景类型 | 错误处理 (兼容性处理) |
| Source (前驱) | `06c597404bba10eadb54f6129ca83557d268d211` |
| Target (变更) | `1cb92da22ca0b801dbd4741e7bc28c5ac17c8c9a` |
| 提交信息 | 兼容严格模式企业存量账号编辑过程中存在的历史数据 |
| 文件数 | 3 |
| 变更行数 | +20/-30 (共 50) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- error-handling-auditor silent failure 检测
- 历史数据兼容边界条件
- logic-simulator 干跑

**覆盖的设计决策:**
- 决策5-error-handling-auditor

**变更文件:**
- `domainservice/src/main/java/com/netease/qiye/domainservice/handler/AccountHandler.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/AccountAction.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/config/CommonConfig.java`

**执行命令:**
```
/super-code-review-cn 06c597404bba10eadb54f6129ca83557d268d211 1cb92da22ca0b801dbd4741e7bc28c5ac17c8c9a
```

### Batch 13: 删除代码 (移除迁移目录)

| 属性 | 值 |
|------|------|
| 场景类型 | 删除代码 (移除迁移目录) |
| Source (前驱) | `4e4df1579c3dfe3f7726164f58a7410bb9c94519` |
| Target (变更) | `b183a7c5da5d56fd5eb32c3ef85e2844d88bed2d` |
| 提交信息 | chore: 移除已迁移的 docs 目录 |
| 文件数 | 12 |
| 变更行数 | +0/-1344 (共 1344) |
| 规模 | large |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- compliance-auditor
- test-coverage-analyst

**验证重点:**
- change-summarizer 识别删除意图
- Tier 分级（文档文件处理）
- 是否误报无关 issue

**覆盖的设计决策:**
- 决策12-文件分级过滤
- 决策13-change-summarizer

**变更文件:**
- `"qiyeadmin/docs/BackupAction \345\237\272\347\272\277\351\200\232\350\277\207.jpg"`
- `qiyeadmin/docs/integration-test-sharing-article.md`
- `qiyeadmin/docs/run-bug-experiments.sh`
- `qiyeadmin/docs/superpowers/specs/2026-04-18-integration-test-sharing-article-design.md`
- `"qiyeadmin/docs/\344\272\213\345\212\241\345\233\236\346\273\232\345\244\261\350\264\245-1.jpg"`
- `"qiyeadmin/docs/\344\272\213\345\212\241\345\233\236\346\273\232\345\274\202\345\270\270-2.jpg"`
- `"qiyeadmin/docs/\346\263\250\351\207\212 getRuleMax \346\235\203\351\231\220\346\240\241\351\252\214-1.jpg"`
- `"qiyeadmin/docs/\346\263\250\351\207\212 getRuleMax \346\235\203\351\231\220\346\240\241\351\252\214-2.jpg"`
- `"qiyeadmin/docs/\346\263\250\351\207\212\345\205\263\350\201\224\350\241\250\346\270\205\347\220\206 -2.jpg"`
- `"qiyeadmin/docs/\346\263\250\351\207\212\345\205\263\350\201\224\350\241\250\346\270\205\347\220\206-1.png"`
- ... 共 12 个文件

**执行命令:**
```
/super-code-review-cn 4e4df1579c3dfe3f7726164f58a7410bb9c94519 b183a7c5da5d56fd5eb32c3ef85e2844d88bed2d
```

### Batch 14: 大量新增文件 (14文件)

| 属性 | 值 |
|------|------|
| 场景类型 | 大量新增文件 (14文件) |
| Source (前驱) | `4d56549e148af316c214f637c8769efd69d7424f` |
| Target (变更) | `f1fbdc1584f05866e82e7bdb1c0df0417f99673c` |
| 提交信息 | test: 新增 AccountMaillistPermActionTest 并补充 8 个测试文件的 step/verify 标注 |
| 文件数 | 14 |
| 变更行数 | +1247/-22 (共 1269) |
| 规模 | large |
| 预期 CHANGE_TYPE | `test_only` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- test-coverage-analyst
- bug-detector

**验证重点:**
- impact-analyzer 新依赖分析
- 新增文件的 Tier 归类
- chunked 模式处理

**覆盖的设计决策:**
- 决策6-impact-analyzer
- 决策12-Tier分级
- 决策19-Token预算

**变更文件:**
- `qiyeadmin/openspec/changes/audit-integration-test-completeness/.openspec.yaml`
- `qiyeadmin/openspec/changes/audit-integration-test-completeness/design.md`
- `qiyeadmin/openspec/changes/audit-integration-test-completeness/proposal.md`
- `qiyeadmin/openspec/changes/audit-integration-test-completeness/tasks.md`
- `"qiyeadmin/src/test/doc/Action\345\261\202\351\233\206\346\210\220\346\265\213\350\257\225\345\274\200\345\217\221\350\277\233\345\272\246\350\241\250.md"`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/AccountActionGetListIntegrationTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/AccountMaillistPermActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/BurypointActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/MailMoveActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/MiniappActionTest.java`
- ... 共 14 个文件

**执行命令:**
```
/super-code-review-cn 4d56549e148af316c214f637c8769efd69d7424f f1fbdc1584f05866e82e7bdb1c0df0417f99673c
```

### Batch 15: 混合变更 (功能放量)

| 属性 | 值 |
|------|------|
| 场景类型 | 混合变更 (功能放量) |
| Source (前驱) | `fda4c435d7376fd7893e8600159b1da82baf8dbf` |
| Target (变更) | `789a5051429b1e9f342e4f84b044d32c0b36378c` |
| 提交信息 | misc: 通讯录允许查看不可见账号偏好，补充功能放量 |
| 文件数 | 4 |
| 变更行数 | +33/-0 (共 33) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- commit message 理解
- 功能放量开关相关风险
- impact-analyzer 搜索引用

**覆盖的设计决策:**
- 决策17-commit message利用

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/AddressAction.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/OrgAction.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/bean/OrgBasicInfo.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/util/FuncFilterHelper.java`

**执行命令:**
```
/super-code-review-cn fda4c435d7376fd7893e8600159b1da82baf8dbf 789a5051429b1e9f342e4f84b044d32c0b36378c
```

### Batch 16: 小 diff 安全相关 bugfix

| 属性 | 值 |
|------|------|
| 场景类型 | 小 diff 安全相关 bugfix |
| Source (前驱) | `0c3614fdc8013ce710b3d440fda59c53aeae6b63` |
| Target (变更) | `0583995a577651b9cb2d6da18bd18ceaa9f68dbd` |
| 提交信息 | fix安全邮箱导出问题 |
| 文件数 | 2 |
| 变更行数 | +13/-3 (共 16) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- 安全邮箱导出权限问题
- FAST_MODE + security 叠加
- bug-detector 安全 pattern

**覆盖的设计决策:**
- 决策8-FAST_MODE
- 决策13-security_related
- 决策14-bug-patterns

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/AccountAction.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/service/impl/OrgEmailAuthServiceImpl.java`

**执行命令:**
```
/super-code-review-cn 0c3614fdc8013ce710b3d440fda59c53aeae6b63 0583995a577651b9cb2d6da18bd18ceaa9f68dbd
```

### Batch 17: 缓存修复 (key唯一性)

| 属性 | 值 |
|------|------|
| 场景类型 | 缓存修复 (key唯一性) |
| Source (前驱) | `bc551a683113cad6024d016f646661625e255b7d` |
| Target (变更) | `bbff65c65f3abea1bd53376bfd38d3c400ee47ee` |
| 提交信息 | misc: mailaccount_id不使用方法层缓存（key全局不唯一） |
| 文件数 | 3 |
| 变更行数 | +0/-7 (共 7) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- logic-simulator
- error-handling-auditor
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 缓存一致性分析
- impact-analyzer 搜索缓存使用
- logic-simulator 竞态分析

**覆盖的设计决策:**
- 决策6-impact-analyzer全仓库搜索
- 决策16-交叉验证

**变更文件:**
- `qiyecommon/src/main/java/com/netease/qiye/commons/common/consts/cache/MethodCacheConsts.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/AccountService.java`
- `qiyemail/src/main/java/com/netease/qiye/org/cache/AccountCacheManager.java`

**执行命令:**
```
/super-code-review-cn bc551a683113cad6024d016f646661625e255b7d bbff65c65f3abea1bd53376bfd38d3c400ee47ee
```

### Batch 18: 中 diff 新功能 (设备管控)

| 属性 | 值 |
|------|------|
| 场景类型 | 中 diff 新功能 (设备管控) |
| Source (前驱) | `dc8d853257e0bb57e7dbc20e519455381a77a910` |
| Target (变更) | `344f25e9fdb703fed8bf5a223fac0f9bdde6ce9e` |
| 提交信息 | feat: 支持多MAC地址和device_id的设备管控 |
| 文件数 | 3 |
| 变更行数 | +205/-37 (共 242) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- type-design-reviewer
- compliance-auditor

**验证重点:**
- 设备管控安全风险
- MAC 地址格式验证
- type-design-reviewer 输入校验

**覆盖的设计决策:**
- 决策11-type-design-reviewer
- 决策14-bug-patterns安全

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/SecDeviceAction.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/org/SecDeviceDetailInfo.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/SecDeviceService.java`

**执行命令:**
```
/super-code-review-cn dc8d853257e0bb57e7dbc20e519455381a77a910 344f25e9fdb703fed8bf5a223fac0f9bdde6ce9e
```

### Batch 19: 大 diff 新功能 (报告系统)

| 属性 | 值 |
|------|------|
| 场景类型 | 大 diff 新功能 (报告系统) |
| Source (前驱) | `ecbe2068ab74c9b23154af2d1f39f9e2b0a003db` |
| Target (变更) | `4d29b9b8e50508d871a10f1d966dddf52b650d49` |
| 提交信息 | feat: 集成测试可读报告模式 (-Dtest.report=verbose) |
| 文件数 | 14 |
| 变更行数 | +2324/-456 (共 2780) |
| 规模 | large |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- chunked 模式触发
- Token 预算估算
- 报告格式化逻辑

**覆盖的设计决策:**
- 决策19-Token预算化
- 决策8-分层文件引用

**变更文件:**
- `.claude/skills/qiyeadmin-integration-test/SKILL.md`
- `"qiyeadmin/doc/\351\233\206\346\210\220\346\265\213\350\257\225\344\275\277\347\224\250\346\224\273\347\225\245.md"`
- `qiyeadmin/src/test/doc/action-details/IndexAction.md`
- `qiyeadmin/src/test/doc/action-details/NotifyAction.md`
- `qiyeadmin/src/test/doc/action-details/SubscribeAction.md`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/BlackUserActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/IndexActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/NotifyActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/SubscribeActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/base/BaseIntegrationTest.java`
- ... 共 14 个文件

**执行命令:**
```
/super-code-review-cn ecbe2068ab74c9b23154af2d1f39f9e2b0a003db 4d29b9b8e50508d871a10f1d966dddf52b650d49
```

### Batch 20: 极小 diff 单行修复

| 属性 | 值 |
|------|------|
| 场景类型 | 极小 diff 单行修复 |
| Source (前驱) | `0875b5352d9475d0c1b1906162dfd3ebc08104b8` |
| Target (变更) | `fed46eead695a4f5531a69ec4c67c326d996bb74` |
| 提交信息 | fix(sync): 修复企业账号离职同步任务中断条件判断错误 |
| 文件数 | 1 |
| 变更行数 | +1/-1 (共 2) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- 极小 diff 边界情况
- 单行条件判断 bug 识别
- change-summarizer 精确描述

**覆盖的设计决策:**
- 决策8-小diff快速通道

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/backend/CorpAccountLeavingSyncJob.java`

**执行命令:**
```
/super-code-review-cn 0875b5352d9475d0c1b1906162dfd3ebc08104b8 fed46eead695a4f5531a69ec4c67c326d996bb74
```

### Batch 21: 中 diff 新功能 (搜索)

| 属性 | 值 |
|------|------|
| 场景类型 | 中 diff 新功能 (搜索) |
| Source (前驱) | `dd03fb93b59bb695577358c48eae0692558a1653` |
| Target (变更) | `2e5b57415753e6348d4ecaede2ca7b75245972f2` |
| 提交信息 | feat: 新增在线账号邮箱搜索功能 |
| 文件数 | 6 |
| 变更行数 | +117/-2 (共 119) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 搜索功能 SQL 注入风险
- 性能（搜索接口）
- impact-analyzer 搜索引用

**覆盖的设计决策:**
- 决策6-impact-analyzer
- 决策14-bug-patterns

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/SecDeviceAction.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/org/SecDeviceDetailInfo.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/SecDeviceService.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/cond/SecDeviceInfoSearchCond.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/SecDeviceInfoDao.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/SecDeviceInfoDao.xml`

**执行命令:**
```
/super-code-review-cn dd03fb93b59bb695577358c48eae0692558a1653 2e5b57415753e6348d4ecaede2ca7b75245972f2
```

### Batch 22: 极小配置变更 (阈值调整)

| 属性 | 值 |
|------|------|
| 场景类型 | 极小配置变更 (阈值调整) |
| Source (前驱) | `41a38014359fac09b672feaed583df47257afdd4` |
| Target (变更) | `3720c678c7e59a3730136c3a5cf0a858c760226b` |
| 提交信息 | misc: 公共账号列表归属部门过滤提升至2000 |
| 文件数 | 1 |
| 变更行数 | +1/-1 (共 2) |
| 规模 | tiny |
| 预期 CHANGE_TYPE | `config_only` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- config_only 模式识别
- 阈值变更风险（整数溢出？）
- FAST_MODE 触发

**覆盖的设计决策:**
- 决策13-变更类型感知
- 决策24-性能问题量化

**变更文件:**
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/PublicAccountDao.xml`

**执行命令:**
```
/super-code-review-cn 41a38014359fac09b672feaed583df47257afdd4 3720c678c7e59a3730136c3a5cf0a858c760226b
```

### Batch 23: Revert 回滚操作

| 属性 | 值 |
|------|------|
| 场景类型 | Revert 回滚操作 |
| Source (前驱) | `6f1ed77dcb3086da88c34cd704668ebbb0d8ae64` |
| Target (变更) | `2ea710eacce64398d65e08bc6373b16cd68aa73e` |
| 提交信息 | Revert "新增出海3.0易采购类型支持（SYS_TYPE_EASE_SOURCING），实现与mailGo、leadsNavi三者互斥，优先级ease_sourcing > leads_navi > mail_go" |
| 文件数 | 5 |
| 变更行数 | +16/-54 (共 70) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- Revert 识别和理解
- 删除代码的审查质量
- 影响范围分析

**覆盖的设计决策:**
- 决策13-change-summarizer
- 决策6-impact-analyzer

**变更文件:**
- `domainservice/src/main/java/com/netease/qiye/domainservice/handler/OrgHandler.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/consts/OrgConsts.java`
- `qiyemail/pom.xml`
- `qiyemail/src/main/java/com/netease/qiye/mail/mailapi/impl/HmailAccountApi.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/MailGoMarkService.java`

**执行命令:**
```
/super-code-review-cn 6f1ed77dcb3086da88c34cd704668ebbb0d8ae64 2ea710eacce64398d65e08bc6373b16cd68aa73e
```

### Batch 24: 大 diff 测试重写 (18文件)

| 属性 | 值 |
|------|------|
| 场景类型 | 大 diff 测试重写 (18文件) |
| Source (前驱) | `51821083fa5a71c7189b051523f8660d967c1108` |
| Target (变更) | `e5f332f178d96dc9bc5b626d9859021b560d6a7b` |
| 提交信息 | test: 按D7规范重写第1批18个ActionTest（D1-D7七维度场景，全量回归75/75通过） |
| 文件数 | 18 |
| 变更行数 | +6268/-2317 (共 8585) |
| 规模 | large |
| 预期 CHANGE_TYPE | `test_only` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- test-coverage-analyst
- bug-detector

**验证重点:**
- test_only 模式 2 agent
- chunked 模式处理大 diff
- 测试代码质量审查

**覆盖的设计决策:**
- 决策13-变更类型感知
- 决策19-Token预算化

**变更文件:**
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/AdminActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/AppAccessActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/BirdActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/DashiActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/DomainLoginActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/EmailSettingsActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/FileActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/IndexActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/LdapActionTest.java`
- `qiyeadmin/src/test/java/com/netease/qiye/admin/action/LoginActionTest.java`
- ... 共 18 个文件

**执行命令:**
```
/super-code-review-cn 51821083fa5a71c7189b051523f8660d967c1108 e5f332f178d96dc9bc5b626d9859021b560d6a7b
```

### Batch 25: 安全报告修复

| 属性 | 值 |
|------|------|
| 场景类型 | 安全报告修复 |
| Source (前驱) | `610bc90525f7a90f7c3786787754610f18c7986d` |
| Target (变更) | `45a30451ef78ea6e1fa3bb1a25331e11994cb6fb` |
| 提交信息 | fix企业安全报告的问题 |
| 文件数 | 3 |
| 变更行数 | +64/-8 (共 72) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 安全报告生成逻辑
- 数据脱敏问题
- 报告完整性

**覆盖的设计决策:**
- 决策14-bug-patterns
- 决策15-Scope-Aware

**变更文件:**
- `domainservice/src/main/webapp/WEB-INF/template/sec_level_notify_admin.htm`
- `qiyeadmin/src/main/webapp/WEB-INF/template/sec_level_notify_admin.htm`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/SecLevelNotifyService.java`

**执行命令:**
```
/super-code-review-cn 610bc90525f7a90f7c3786787754610f18c7986d 45a30451ef78ea6e1fa3bb1a25331e11994cb6fb
```

### Batch 26: 删除代码+日志优化

| 属性 | 值 |
|------|------|
| 场景类型 | 删除代码+日志优化 |
| Source (前驱) | `45189f13bdbac8ab0626ad2f52d4c48049c7b8ae` |
| Target (变更) | `3310262716580c0342a388b0dd6116f88792ebf8` |
| 提交信息 | misc: 优化踢设备下线操作日志 |
| 文件数 | 1 |
| 变更行数 | +27/-59 (共 86) |
| 规模 | small |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- 大量删除代码识别
- 操作日志完整性
- 审计追踪风险

**覆盖的设计决策:**
- 决策13-change-summarizer

**变更文件:**
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/SecDeviceAction.java`

**执行命令:**
```
/super-code-review-cn 45189f13bdbac8ab0626ad2f52d4c48049c7b8ae 3310262716580c0342a388b0dd6116f88792ebf8
```

### Batch 27: Bugfix (数据丢失)

| 属性 | 值 |
|------|------|
| 场景类型 | Bugfix (数据丢失) |
| Source (前驱) | `08cf1d6c36760052c1de75abe9c1661a14f88607` |
| Target (变更) | `082f3848be576b9366f73684b5b1a6314b590a4b` |
| 提交信息 | misc:【售后普通】离职交接记录丢失(https://jira.mail.netease.com/browse/QIYE163-11648） |
| 文件数 | 2 |
| 变更行数 | +0/-86 (共 86) |
| 规模 | small |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 是 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- error-handling-auditor

**验证重点:**
- 数据丢失 bug 分析
- 交接逻辑完整性
- 边界条件

**覆盖的设计决策:**
- 决策8-小diff快速通道
- 决策15-Scope-Aware

**变更文件:**
- `qiyemail/src/main/java/com/netease/qiye/mail/common/listener/AccountHandoverListener.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/common/monitor/AccountMonitor.java`

**执行命令:**
```
/super-code-review-cn 08cf1d6c36760052c1de75abe9c1661a14f88607 082f3848be576b9366f73684b5b1a6314b590a4b
```

### Batch 28: 安全功能增强 (设备管控)

| 属性 | 值 |
|------|------|
| 场景类型 | 安全功能增强 (设备管控) |
| Source (前驱) | `88aabb888f04d7fde1cf9598d45a5e249c7c1650` |
| Target (变更) | `f7f33c586a38a2dfd67c648e029d538fc31743e6` |
| 提交信息 | feat: 设备管控优化，管控规则支持app_no_match_deny |
| 文件数 | 4 |
| 变更行数 | +29/-3 (共 32) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 安全策略绕过风险
- 默认拒绝策略
- logic-simulator 状态机分析

**覆盖的设计决策:**
- 决策13-security_related
- 决策26-状态机模式

**变更文件:**
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/org/SecDeviceOrgRule.java`
- `qiyecommon/src/main/java/com/netease/qiye/commons/common/consts/SecDeviceConsts.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/SecDeviceService.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/qiyeorg/SecDeviceRuleDao.xml`

**执行命令:**
```
/super-code-review-cn 88aabb888f04d7fde1cf9598d45a5e249c7c1650 f7f33c586a38a2dfd67c648e029d538fc31743e6
```

### Batch 29: Bugfix (权限泄漏)

| 属性 | 值 |
|------|------|
| 场景类型 | Bugfix (权限泄漏) |
| Source (前驱) | `0c3a090edd737e75a2240dee1e29772a2e3b8a17` |
| Target (变更) | `08043c918228df186f8338bcf97fe76147fd17c3` |
| 提交信息 | bugfix: 企业设置不可见再新建的域名，接口接口查询通讯录域名仍可见——https://jira.mail.netease.com/browse/QIYE163-9536 |
| 文件数 | 3 |
| 变更行数 | +3/-12 (共 15) |
| 规模 | medium |
| 预期 CHANGE_TYPE | `security_related` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer
- bug-detector
- impact-analyzer
- error-handling-auditor
- logic-simulator
- test-coverage-analyst
- compliance-auditor

**验证重点:**
- 权限泄漏检测
- 通讯录可见性逻辑
- 影响范围（所有域名查询接口）

**覆盖的设计决策:**
- 决策14-bug-patterns
- 决策6-impact-analyzer

**变更文件:**
- `qiyecommon/src/main/java/com/netease/qiye/commons/bean/OrgDomain.java`
- `qiyemail/src/main/java/com/netease/qiye/mail/service/DomainService.java`
- `qiyeorg/src/main/java/com/netease/qiye/org/dao/impl/DomainDaoImpl.java`

**执行命令:**
```
/super-code-review-cn 0c3a090edd737e75a2240dee1e29772a2e3b8a17 08043c918228df186f8338bcf97fe76147fd17c3
```

### Batch 30: 超大 diff (218文件 SpringBoot改造)

| 属性 | 值 |
|------|------|
| 场景类型 | 超大 diff (218文件 SpringBoot改造) |
| Source (前驱) | `e4eb65bd2b4833d70944166974ca28f4c11ea7b4` |
| Target (变更) | `ed037c32b342a03886bd12233d07838e0e920022` |
| 提交信息 | misc:管理平台springboot改造&集成测试开发（https://docs.popo.netease.com/lingxi/2ddc67bef5374369947c60ded8852069） |
| 文件数 | 218 |
| 变更行数 | +25629/-2837 (共 28466) |
| 规模 | huge |
| 预期 CHANGE_TYPE | `normal` |
| FAST_MODE | 否 |

**预期触发的 Agent:**
- change-summarizer

**验证重点:**
- abort-with-summary 或 per-file 模式
- Token 预算超限处理
- 报告降级策略

**覆盖的设计决策:**
- 决策19-Token预算化
- 决策8-分层文件引用

**变更文件:**
- `.mvn/jvm.config`
- `pom.xml`
- `qiyeadmin/conf/dev/qiye_yixin.properties`
- `qiyeadmin/doc/mysql_org.sql`
- `qiyeadmin/pom.xml`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/QiyeAdminApplication.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/action/BaseAction.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/config/ApolloConfigFactory.java`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/{config/HttpClientConfig.java => spring/OkHttpClientConfiguration.java}`
- `qiyeadmin/src/main/java/com/netease/qiye/admin/util/RequestHelper.java`
- ... 共 218 个文件

**执行命令:**
```
/super-code-review-cn e4eb65bd2b4833d70944166974ca28f4c11ea7b4 ed037c32b342a03886bd12233d07838e0e920022
```

## 3. 覆盖矩阵

### 设计决策覆盖
| 设计决策 | 覆盖批次 |
|---------|---------|
| 决策11-type-design-reviewer | #4, #11, #18 |
| 决策12-Tier分级 | #14 |
| 决策12-文件分级过滤 | #5, #13 |
| 决策13-change-summarizer | #13, #23, #26 |
| 决策13-security_related | #8, #16, #28 |
| 决策13-变更类型感知 | #6, #7, #22, #24 |
| 决策14-bug-patterns | #16, #21, #25, #29 |
| 决策14-bug-patterns安全 | #18 |
| 决策14-bug-patterns知识库 | #8 |
| 决策15-Scope-Aware | #8, #25, #27 |
| 决策16-交叉验证 | #3, #4, #17 |
| 决策17-commit message利用 | #2, #15 |
| 决策19-Token预算 | #14 |
| 决策19-Token预算化 | #5, #19, #24, #30 |
| 决策22-FAST_MODE agent调整 | #1 |
| 决策22-test_only模式2 agent | #6 |
| 决策23-强制验证规则 | #3 |
| 决策24-性能问题量化 | #22 |
| 决策24-性能问题量化验证 | #10 |
| 决策26-状态机模式 | #28 |
| 决策30-并发感知FAST_MODE | #9 |
| 决策31-diff-index并发标记 | #9 |
| 决策33-Tier3配置覆盖 | #7 |
| 决策5-error-handling-auditor | #12 |
| 决策6-impact-analyzer | #14, #21, #23, #29 |
| 决策6-impact-analyzer全仓库搜索 | #3, #17 |
| 决策8-FAST_MODE | #16 |
| 决策8-SafeList安全 | #4 |
| 决策8-分层文件引用 | #19, #30 |
| 决策8-小diff快速通道 | #1, #2, #20, #27 |

### 场景覆盖
| 场景 | 批次 |
|------|------|
| FAST_MODE (小 diff) | #1, #2, #10, #11, #16, #20, #22, #26, #27 |
| 全量 7 Agent | #3, #4, #8, #9, #12, #15, #17, #18, #19, #21, #23, #25, #28, #29 |
| test_only 模式 | #5, #6, #14, #24 |
| config_only 模式 | #7, #22 |
| security_related | #4, #8, #16, #18, #28, #29 |
| chunked 模式 (大 diff) | #5, #13, #14, #19, #24, #30 |
| 并发/竞态代码 | #9, #17 |
| 缓存相关 | #3, #9, #17 |
| 删除代码 | #13, #23, #26 |
| 新增文件 | #14, #24 |
| 性能优化 | #10, #22 |
| 错误处理 | #12, #27 |
| 序列化/类型设计 | #4, #11 |
| Revert 回滚 | #23 |

## 4. 执行优先级

按验证价值排序（高 -> 低）：

| 优先级 | 批次 | 场景 | 验证价值 |
|--------|------|------|---------|
| P0 | #1 | 小 diff 纯 bugfix | 最基本场景，验证核心流程 |
| P0 | #20 | 极小 diff 单行修复 | 极小 diff 边界，验证 FAST_MODE 正确性 |
| P0 | #3 | 中 diff bugfix (缓存+集群) | 缓存+集群问题，验证多 agent 协作 |
| P0 | #8 | 安全相关 (设备规则检查) | 安全设备管控，验证 security_related |
| P0 | #5 | 超大 diff (106文件) | 超大 diff，验证 chunked 模式 |
| P0 | #6 | 纯测试变更 (test_only) | 纯测试，验证 test_only 模式 |
| P0 | #7 | 纯配置变更 (config_only) | 纯配置，验证 config_only 模式 |
| P1 | #30 | 超大 diff (218文件 SpringBoot改造) | 最大 diff 218文件，验证 abort 策略 |
| P1 | #4 | 中 diff 重构 (枚举+安全) | 重构+安全，验证 type-design-reviewer |
| P1 | #9 | 并发代码 (缓存key+集群) | 并发缓存，验证 has_concurrency_code |
| P1 | #13 | 删除代码 (移除迁移目录) | 大量删除，验证 Tier 分级 |
| P1 | #24 | 大 diff 测试重写 (18文件) | 大 diff test_only，验证 chunked + test_only |
| P1 | #29 | Bugfix (权限泄漏) | 权限泄漏，验证 bug-detector 安全 pattern |
| P2 | #10 | 性能优化 (接口性能) | 性能优化，验证性能量化规则 |
| P2 | #11 | 序列化变更 (JSON兼容) | 序列化兼容，验证 type-design-reviewer |
| P2 | #14 | 大量新增文件 (14文件) | 新增文件，验证 impact-analyzer |
| P2 | #19 | 大 diff 新功能 (报告系统) | 大 diff 功能，验证 token 预算 |
| P2 | #23 | Revert 回滚操作 | Revert，验证 change-summarizer |
| P2 | #28 | 安全功能增强 (设备管控) | 安全增强，验证状态机模式 |
| P3 | #2 | 小 diff 新功能 | 小 diff 新功能，FAST_MODE 基本验证 |
| P3 | #12 | 错误处理 (兼容性处理) | 错误处理，error-handling-auditor |
| P3 | #15 | 混合变更 (功能放量) | 混合变更，commit message 理解 |
| P3 | #16 | 小 diff 安全相关 bugfix | 小 diff 安全 bugfix，FAST_MODE + security |
| P3 | #17 | 缓存修复 (key唯一性) | 缓存修复，impact-analyzer 搜索 |
| P3 | #18 | 中 diff 新功能 (设备管控) | 设备管控新功能 |
| P3 | #21 | 中 diff 新功能 (搜索) | 搜索功能，SQL 注入风险 |
| P3 | #22 | 极小配置变更 (阈值调整) | 极小配置变更，阈值调整 |
| P3 | #25 | 安全报告修复 | 安全报告修复 |
| P3 | #26 | 删除代码+日志优化 | 删除代码+日志 |
| P3 | #27 | Bugfix (数据丢失) | 数据丢失 bugfix |

### 推荐执行顺序

**第一轮（P0，7 组）:** 快速验证核心功能是否正常
```
# 按 P0 顺序执行
/super-code-review-cn 3cac5256323273e6defc04d34220a4f623f2f53e 1fa55f6e82526556b84c32661920473e9e2f9f08  # Batch 1
/super-code-review-cn 0875b5352d9475d0c1b1906162dfd3ebc08104b8 fed46eead695a4f5531a69ec4c67c326d996bb74  # Batch 20
/super-code-review-cn fed46eead695a4f5531a69ec4c67c326d996bb74 bc551a683113cad6024d016f646661625e255b7d  # Batch 3
/super-code-review-cn 208d0f072d664bd3d3f718bfb930a1ff94b37f94 1bf7e43ebf71dadd8a55ecd0dc519a92905fcfed  # Batch 8
/super-code-review-cn 68bf78409f0a6cd6e9918797184490864f5ae28f cb56eebf6ff3d7057f66a206cfe637c0c9259915  # Batch 5
/super-code-review-cn 9db55997931369a5c6eb0282f288c5f6ff598dc2 163268605b8bc5661ad04f66c1545d3c8d3dc4bb  # Batch 6
/super-code-review-cn 2d1a26b8bbf38a8dc03fd4e0e30fd3bb84c2d922 7ec6ed349176f2c22baf068e4c88c8f939439da4  # Batch 7
```

**第二轮（P1，7 组）:** 验证复杂场景和高级功能
```
/super-code-review-cn e4eb65bd2b4833d70944166974ca28f4c11ea7b4 ed037c32b342a03886bd12233d07838e0e920022  # Batch 30
/super-code-review-cn db8b00280236f6e3b97e35545e17b9ef5a7c3812 8503e40f2ce259bbdb92063db4fc779e2c504abb  # Batch 4
/super-code-review-cn a9efff857288da5a05be9509537fc0a5c9dafbb5 57f3cb2ade294d8bd2f06cca6f91a0a5ffa3716b  # Batch 9
/super-code-review-cn 4e4df1579c3dfe3f7726164f58a7410bb9c94519 b183a7c5da5d56fd5eb32c3ef85e2844d88bed2d  # Batch 13
/super-code-review-cn 51821083fa5a71c7189b051523f8660d967c1108 e5f332f178d96dc9bc5b626d9859021b560d6a7b  # Batch 24
/super-code-review-cn 0c3a090edd737e75a2240dee1e29772a2e3b8a17 08043c918228df186f8338bcf97fe76147fd17c3  # Batch 29
```

**第三轮（P2，6 组）:** 补充验证特定 agent 和设计决策
```
/super-code-review-cn 92272e3b037645d508bd428364c22c1a7bb582fa 62a19108dc5371b060a4f0fbd9e309dcbbe03c5a  # Batch 10
/super-code-review-cn cfb99d0424bed4938e12aa95411374ffefd1c215 e940429f1ffe5fc687471c9cd29078e7effd9a75  # Batch 11
/super-code-review-cn 4d56549e148af316c214f637c8769efd69d7424f f1fbdc1584f05866e82e7bdb1c0df0417f99673c  # Batch 14
/super-code-review-cn ecbe2068ab74c9b23154af2d1f39f9e2b0a003db 4d29b9b8e50508d871a10f1d966dddf52b650d49  # Batch 19
/super-code-review-cn 6f1ed77dcb3086da88c34cd704668ebbb0d8ae64 2ea710eacce64398d65e08bc6373b16cd68aa73e  # Batch 23
/super-code-review-cn 88aabb888f04d7fde1cf9598d45a5e249c7c1650 f7f33c586a38a2dfd67c648e029d538fc31743e6  # Batch 28
```

**第四轮（P3，10 组）:** 完整覆盖
```
/super-code-review-cn 5c3470bab46fdcd1ea0029e0020b4a15464b468c d68075c6ab9e04d80968c3b4ca4d3bc8d865b85a  # Batch 2
/super-code-review-cn 06c597404bba10eadb54f6129ca83557d268d211 1cb92da22ca0b801dbd4741e7bc28c5ac17c8c9a  # Batch 12
/super-code-review-cn fda4c435d7376fd7893e8600159b1da82baf8dbf 789a5051429b1e9f342e4f84b044d32c0b36378c  # Batch 15
/super-code-review-cn 0c3614fdc8013ce710b3d440fda59c53aeae6b63 0583995a577651b9cb2d6da18bd18ceaa9f68dbd  # Batch 16
/super-code-review-cn bc551a683113cad6024d016f646661625e255b7d bbff65c65f3abea1bd53376bfd38d3c400ee47ee  # Batch 17
/super-code-review-cn dc8d853257e0bb57e7dbc20e519455381a77a910 344f25e9fdb703fed8bf5a223fac0f9bdde6ce9e  # Batch 18
/super-code-review-cn dd03fb93b59bb695577358c48eae0692558a1653 2e5b57415753e6348d4ecaede2ca7b75245972f2  # Batch 21
/super-code-review-cn 41a38014359fac09b672feaed583df47257afdd4 3720c678c7e59a3730136c3a5cf0a858c760226b  # Batch 22
/super-code-review-cn 610bc90525f7a90f7c3786787754610f18c7986d 45a30451ef78ea6e1fa3bb1a25331e11994cb6fb  # Batch 25
/super-code-review-cn 45189f13bdbac8ab0626ad2f52d4c48049c7b8ae 3310262716580c0342a388b0dd6116f88792ebf8  # Batch 26
/super-code-review-cn 08cf1d6c36760052c1de75abe9c1661a14f88607 082f3848be576b9366f73684b5b1a6314b590a4b  # Batch 27
```

## 附录 A: 批次分布时间覆盖

| 批次 | 位置(最近=0) | 时间段 |
|------|-------------|--------|
| # 1 | 68 | 最近 1-100 |
| # 2 | 240 | 101-300 |
| # 3 | 233 | 101-300 |
| # 4 | 94 | 最近 1-100 |
| # 5 | 57 | 最近 1-100 |
| # 6 | 2 | 最近 1-100 |
| # 7 | 17 | 最近 1-100 |
| # 8 | 175 | 101-300 |
| # 9 | 80 | 最近 1-100 |
| #10 | 43 | 最近 1-100 |
| #11 | 219 | 101-300 |
| #12 | 30 | 最近 1-100 |
| #13 | 0 | 最近 1-100 |
| #14 | 4 | 最近 1-100 |
| #15 | 28 | 最近 1-100 |
| #16 | 212 | 101-300 |
| #17 | 232 | 101-300 |
| #18 | 199 | 101-300 |
| #19 | 13 | 最近 1-100 |
| #20 | 234 | 101-300 |
| #21 | 197 | 101-300 |
| #22 | 35 | 最近 1-100 |
| #23 | 106 | 101-300 |
| #24 | 10 | 最近 1-100 |
| #25 | 765 | 701-1000 (最旧) |
| #26 | 134 | 101-300 |
| #27 | 83 | 最近 1-100 |
| #28 | 202 | 101-300 |
| #29 | 589 | 501-700 |
| #30 | 101 | 101-300 |

## 附录 B: 快速执行脚本

```bash
#!/bin/bash
# 批次验证一键执行脚本
# 仓库: qiye-service-platform

cd /Users/linhengwei/Documents/code/aicode/qiye-service-platform

# Batch 1 [P0] 小 diff 纯 bugfix
# /super-code-review-cn 3cac5256323273e6defc04d34220a4f623f2f53e 1fa55f6e82526556b84c32661920473e9e2f9f08

# Batch 20 [P0] 极小 diff 单行修复
# /super-code-review-cn 0875b5352d9475d0c1b1906162dfd3ebc08104b8 fed46eead695a4f5531a69ec4c67c326d996bb74

# Batch 3 [P0] 中 diff bugfix (缓存+集群)
# /super-code-review-cn fed46eead695a4f5531a69ec4c67c326d996bb74 bc551a683113cad6024d016f646661625e255b7d

# Batch 8 [P0] 安全相关 (设备规则检查)
# /super-code-review-cn 208d0f072d664bd3d3f718bfb930a1ff94b37f94 1bf7e43ebf71dadd8a55ecd0dc519a92905fcfed

# Batch 5 [P0] 超大 diff (106文件)
# /super-code-review-cn 68bf78409f0a6cd6e9918797184490864f5ae28f cb56eebf6ff3d7057f66a206cfe637c0c9259915

# Batch 6 [P0] 纯测试变更 (test_only)
# /super-code-review-cn 9db55997931369a5c6eb0282f288c5f6ff598dc2 163268605b8bc5661ad04f66c1545d3c8d3dc4bb

# Batch 7 [P0] 纯配置变更 (config_only)
# /super-code-review-cn 2d1a26b8bbf38a8dc03fd4e0e30fd3bb84c2d922 7ec6ed349176f2c22baf068e4c88c8f939439da4

# Batch 30 [P1] 超大 diff (218文件 SpringBoot改造)
# /super-code-review-cn e4eb65bd2b4833d70944166974ca28f4c11ea7b4 ed037c32b342a03886bd12233d07838e0e920022

# Batch 4 [P1] 中 diff 重构 (枚举+安全)
# /super-code-review-cn db8b00280236f6e3b97e35545e17b9ef5a7c3812 8503e40f2ce259bbdb92063db4fc779e2c504abb

# Batch 9 [P1] 并发代码 (缓存key+集群)
# /super-code-review-cn a9efff857288da5a05be9509537fc0a5c9dafbb5 57f3cb2ade294d8bd2f06cca6f91a0a5ffa3716b

# Batch 13 [P1] 删除代码 (移除迁移目录)
# /super-code-review-cn 4e4df1579c3dfe3f7726164f58a7410bb9c94519 b183a7c5da5d56fd5eb32c3ef85e2844d88bed2d

# Batch 24 [P1] 大 diff 测试重写 (18文件)
# /super-code-review-cn 51821083fa5a71c7189b051523f8660d967c1108 e5f332f178d96dc9bc5b626d9859021b560d6a7b

# Batch 29 [P1] Bugfix (权限泄漏)
# /super-code-review-cn 0c3a090edd737e75a2240dee1e29772a2e3b8a17 08043c918228df186f8338bcf97fe76147fd17c3

# Batch 10 [P2] 性能优化 (接口性能)
# /super-code-review-cn 92272e3b037645d508bd428364c22c1a7bb582fa 62a19108dc5371b060a4f0fbd9e309dcbbe03c5a

# Batch 11 [P2] 序列化变更 (JSON兼容)
# /super-code-review-cn cfb99d0424bed4938e12aa95411374ffefd1c215 e940429f1ffe5fc687471c9cd29078e7effd9a75

# Batch 14 [P2] 大量新增文件 (14文件)
# /super-code-review-cn 4d56549e148af316c214f637c8769efd69d7424f f1fbdc1584f05866e82e7bdb1c0df0417f99673c

# Batch 19 [P2] 大 diff 新功能 (报告系统)
# /super-code-review-cn ecbe2068ab74c9b23154af2d1f39f9e2b0a003db 4d29b9b8e50508d871a10f1d966dddf52b650d49

# Batch 23 [P2] Revert 回滚操作
# /super-code-review-cn 6f1ed77dcb3086da88c34cd704668ebbb0d8ae64 2ea710eacce64398d65e08bc6373b16cd68aa73e

# Batch 28 [P2] 安全功能增强 (设备管控)
# /super-code-review-cn 88aabb888f04d7fde1cf9598d45a5e249c7c1650 f7f33c586a38a2dfd67c648e029d538fc31743e6

# Batch 2 [P3] 小 diff 新功能
# /super-code-review-cn 5c3470bab46fdcd1ea0029e0020b4a15464b468c d68075c6ab9e04d80968c3b4ca4d3bc8d865b85a

# Batch 12 [P3] 错误处理 (兼容性处理)
# /super-code-review-cn 06c597404bba10eadb54f6129ca83557d268d211 1cb92da22ca0b801dbd4741e7bc28c5ac17c8c9a

# Batch 15 [P3] 混合变更 (功能放量)
# /super-code-review-cn fda4c435d7376fd7893e8600159b1da82baf8dbf 789a5051429b1e9f342e4f84b044d32c0b36378c

# Batch 16 [P3] 小 diff 安全相关 bugfix
# /super-code-review-cn 0c3614fdc8013ce710b3d440fda59c53aeae6b63 0583995a577651b9cb2d6da18bd18ceaa9f68dbd

# Batch 17 [P3] 缓存修复 (key唯一性)
# /super-code-review-cn bc551a683113cad6024d016f646661625e255b7d bbff65c65f3abea1bd53376bfd38d3c400ee47ee

# Batch 18 [P3] 中 diff 新功能 (设备管控)
# /super-code-review-cn dc8d853257e0bb57e7dbc20e519455381a77a910 344f25e9fdb703fed8bf5a223fac0f9bdde6ce9e

# Batch 21 [P3] 中 diff 新功能 (搜索)
# /super-code-review-cn dd03fb93b59bb695577358c48eae0692558a1653 2e5b57415753e6348d4ecaede2ca7b75245972f2

# Batch 22 [P3] 极小配置变更 (阈值调整)
# /super-code-review-cn 41a38014359fac09b672feaed583df47257afdd4 3720c678c7e59a3730136c3a5cf0a858c760226b

# Batch 25 [P3] 安全报告修复
# /super-code-review-cn 610bc90525f7a90f7c3786787754610f18c7986d 45a30451ef78ea6e1fa3bb1a25331e11994cb6fb

# Batch 26 [P3] 删除代码+日志优化
# /super-code-review-cn 45189f13bdbac8ab0626ad2f52d4c48049c7b8ae 3310262716580c0342a388b0dd6116f88792ebf8

# Batch 27 [P3] Bugfix (数据丢失)
# /super-code-review-cn 08cf1d6c36760052c1de75abe9c1661a14f88607 082f3848be576b9366f73684b5b1a6314b590a4b

```