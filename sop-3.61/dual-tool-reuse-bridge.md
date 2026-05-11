# 双工具复用桥：SpecKit 大文档 → OpenSpec 小文档

> 本文档定义 v3.61 中 SpecKit 与 OpenSpec 的复用关系。核心不是“迁移”，而是“投影”：大工作区用 SpecKit 形成上游基线，各代码仓用 OpenSpec 消化成本仓变更。

---

## 1. 产物映射

| SpecKit 上游产物 | OpenSpec 下游产物 | 映射方式 |
|------------------|-------------------|----------|
| `constitution.md` | `openspec/project.md` 或 proposal 约束段 | 只投影 MUST/SHOULD 规则，不复制全文 |
| `spec.md` | change 的 delta spec | 按仓职责抽取本仓行为变化 |
| `plan.md` | `design.md` + `handoff.md` | 接口、架构影响、兼容策略按仓拆分 |
| `tasks.md` | 本仓 `tasks.md` | 仓级任务继续细化为可编码任务 |
| `analyze` 结果 | verify 前检查项 | CRITICAL 不得下放，WARNING 要在 handoff 标注 |
| `checklist` | proposal 验收段 | 转成可验证验收条件 |

---

## 2. Projection 目录模板

```text
speckit/projections/<change-name>/
  projection-map.md
  contract.md
  frontend-handoff.md
  backend-handoff.md
```

### projection-map.md

```markdown
# Projection Map: <change-name>

## Upstream
- Spec: ../.specify/specs/<id>/spec.md
- Plan: ../.specify/specs/<id>/plan.md
- Tasks: ../.specify/specs/<id>/tasks.md
- Constitution: ../.specify/constitution.md

## Downstream Changes
| Repo | OpenSpec Change | Handoff | Status |
|------|-----------------|---------|--------|
| frontend-repo | <change-name>-frontend | frontend-handoff.md | Draft |
| backend-repo | <change-name>-backend | backend-handoff.md | Draft |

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

### handoff.md

```markdown
# Handoff: <repo> / <change-name>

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

---

## 3. 投影检查清单

投影前：

- [ ] 上游 SpecKit spec/plan/tasks 指向同一项目部分。
- [ ] 上游任务已经拆到仓级，但没有进入代码细节。
- [ ] 跨仓契约有唯一文件承载。
- [ ] Non-goals 明确。

投影中：

- [ ] 每条上游行为只分配给拥有它的仓。
- [ ] 共享契约只放在 `contract.md`，仓内只引用。
- [ ] 宪法 MUST 进入所有相关 handoff。
- [ ] 不把上游背景复制到仓内 OpenSpec。

投影后：

- [ ] 每个参与仓都有且只有一个对应 OpenSpec change。
- [ ] 各仓 proposal 能独立解释本仓要做什么。
- [ ] 各仓 delta spec 加起来覆盖上游本轮行为变化。
- [ ] 没有两个仓同时声明拥有同一行为事实。

---

## 4. 常见误区

**误区一：把 SpecKit spec 全文复制到每个仓。**  
应对：仓内 OpenSpec 只写本仓行为，使用链接引用上游。

**误区二：大工作区也维护 OpenSpec specs。**  
应对：大工作区维护的是上游基线和投影，不维护代码级 living spec。

**误区三：前端发现接口不合理，直接改自己的 delta spec。**  
应对：先回到 `contract.md` 修改契约，再同步影响到后端 handoff。

**误区四：每个小需求都跑 SpecKit。**  
应对：已有基线足够时，只走 OpenSpec。SpecKit 用于项目部分建基和歧义回收。

---

## 5. 最小可执行规则

团队只记住这四条也能跑通 v3.61：

1. 大工作区用 SpecKit 写大规格。
2. `projections/` 把大规格拆成各仓 handoff。
3. 各仓用 OpenSpec 把 handoff 变成 proposal/tasks/delta spec。
4. 做完后各仓 archive，大工作区只沉淀契约、ADR 和经验。

