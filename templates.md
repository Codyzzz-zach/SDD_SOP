# AISDD-SOP 模板库

> 标注说明：**必填** = 每次必须完成 | 选填 = 根据项目情况选用

---

## 需求文档模板

```markdown
# [功能名称] 需求文档

## 背景与目标
<!-- 必填：为什么做，解决什么问题 -->

## 需求范围
<!-- 必填：包含什么 / 不包含什么 -->

## 验收标准
<!-- 必填：可验证的通过条件，每条以 "Given...When...Then..." 或明确断言表达 -->
1.
2.
3.

## 非功能需求
<!-- 选填：性能、安全、兼容性等 -->

## 依赖与风险
<!-- 选填：外部依赖、已知风险 -->

## 优先级与排期
<!-- 必填 -->
- 优先级：P0 / P1 / P2
- 目标迭代：
```

---

## 设计文档模板

```markdown
# [功能名称] 设计文档

## 需求摘要
<!-- 必填：一句话描述 + 需求文档链接 -->

## 方案概述
<!-- 必填：整体方案描述，附架构图/流程图 -->

## 接口定义
<!-- 必填：API 路径、方法、请求/响应结构 -->

## 数据模型
<!-- 必填：新增/修改的表结构或数据结构 -->

## 技术决策
<!-- 选填：关键决策及理由，为什么选 A 不选 B -->

## 风险与应对
<!-- 选填：技术风险及缓解方案 -->

## 检查点
<!-- 必填：设计评审通过后方可进入开发 -->
- [ ] 设计评审已完成
- [ ] 接口定义已与前端/客户端对齐
```

---

## 代码审查清单

```markdown
# 代码审查

## 基本信息
- 审查人：
- 提交人：
- 关联需求/设计文档：

## 审查项
- [ ] 代码符合设计文档意图
- [ ] 无明显安全漏洞（注入、XSS、敏感数据泄露）
- [ ] 错误处理完善，无未捕获异常
- [ ] 关键逻辑有单元测试覆盖
- [ ] 无硬编码的配置值（使用配置文件/环境变量）
- [ ] 命名清晰，无歧义缩写
- [ ] 无冗余代码或被注释掉的代码块

## 审查意见
<!-- 按严重程度分类 -->
### 必须修改（阻塞合并）
-

### 建议修改（不阻塞合并）
-

### 讨论项
-
```

---

## 测试报告模板

```markdown
# [功能名称] 测试报告

## 测试范围
<!-- 必填：本次测试覆盖的功能点 -->

## 测试结果
| 类别 | 用例数 | 通过 | 失败 | 阻塞 |
|------|--------|------|------|------|
| 功能测试 | | | | |
| 回归测试 | | | | |

## 缺陷清单
| 编号 | 描述 | 严重程度 | 状态 |
|------|------|----------|------|
| | | P0/P1/P2/P3 | 新建/修复中/已验证 |

## 发布建议
<!-- 必填 -->
- [ ] 建议发布
- [ ] 建议延期（原因：___）
```

---

## 迭代回顾模板

```markdown
# Sprint [编号] 回顾

## 完成情况
- 计划需求数：
- 完成需求数：
- 遗留缺陷数：

## 做得好的
-

## 需要改进的
-

## 行动项
| 改进项 | 负责人 | 完成时间 |
|--------|--------|----------|
| | | |
```

---

## v3.61 Projection Map 模板

```markdown
# Projection Map: [change-name]

## Upstream
- SpecKit Spec:
- SpecKit Plan:
- SpecKit Tasks:
- Constitution:

## Downstream Changes
| Repo | OpenSpec Change | Handoff | Status |
|------|-----------------|---------|--------|
| frontend-repo | | frontend-handoff.md | Draft |
| backend-repo | | backend-handoff.md | Draft |

## Shared Contract
- contract.md

## Non-goals
-

## Completion
- [ ] Frontend change archived
- [ ] Backend change archived
- [ ] Contract conflicts resolved
- [ ] ADR / lessons updated if needed
```

---

## v3.61 Handoff 模板

```markdown
# Handoff: [repo] / [change-name]

## Upstream References
- Spec:
- Plan:
- Contract:

## This Repo Owns
-

## This Repo Does Not Own
-

## Required Behavior Changes
-

## Contract Touchpoints
-

## Acceptance
-

## Constraints From Constitution
-
```
