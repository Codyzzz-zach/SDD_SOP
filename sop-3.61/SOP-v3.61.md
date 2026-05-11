# SOP v3.61：SpecKit 上游建基，OpenSpec 下游迭代

> 设计目标：让 SpecKit 和 OpenSpec 真正复用各自强项。SpecKit 只在大工作区建立项目级基线文档，OpenSpec 只在前端、后端等代码仓维护可执行的小规格与变更历史。

---

## 0. v3.61 修正了什么

v3.6 Pro 的问题不在于工具选错，而在于工具放置位置过重：

- 把 SpecKit 放进每个新仓，导致前端、后端、协调区都可能重复建基。
- 把 SpecKit 产物整体迁移成 OpenSpec，容易把项目叙事、架构背景和代码行为事实混在一起。
- Foundation、Transition、Iteration 三阶段太像一次性迁移项目，不像持续 SDD 工作方式。
- 没有明确说明“大工作区的大文档”如何被前后端复用成“小工作区的小文档”。

v3.61 的核心改动：

| 维度 | v3.6 Pro | v3.61 |
|------|----------|-------|
| SpecKit 位置 | 每个仓都可能初始化 | 只在大工作区初始化 |
| OpenSpec 位置 | 大工作区与代码仓都可能使用 | 只在代码仓作为 living spec |
| 大文档角色 | Foundation 后迁移 | 持续作为上游基线 |
| 小文档角色 | 从 SpecKit 转换而来 | 从上游基线投影成本仓 change |
| 工具关系 | SpecKit → OpenSpec 迁移 | SpecKit → OpenSpec 投影 |

一句话：**SpecKit 负责“想清楚整个项目或项目部分”，OpenSpec 负责“把本仓这次要改什么做清楚、做完并归档”。**

---

## 1. 适用边界

适用：

- 大项目中的某个子系统、业务域或跨仓功能，需要先扫现状再定方案。
- 前后端、服务端、客户端等多个仓要围绕同一目标并发开发。
- 已有项目规格散落，需要从代码与现有文档中提炼一份上游基线。
- 需要真正执行 SDD：先有规格基线，再有仓内变更，再用 specs 反哺事实。

不适用：

- 单仓小修小补：直接走 v3.6 Flash 的最小 OpenSpec 流。
- 完全没有跨仓协同、也不需要项目级上下文的任务。
- 只想写一次性 PRD，不打算让文档参与后续开发。

---

## 2. 工作区结构

```text
workspace-root/
  AGENTS.md
  speckit/                         # 大工作区项目级 SDD 基线
    .specify/
      constitution.md              # 项目/子系统不可违背原则
      specs/
        001-<domain-or-module>/
          spec.md                  # 上游大规格：目标、领域行为、跨仓约束
          plan.md                  # 上游计划：架构影响、仓职责、接口路线
          tasks.md                 # 上游任务分解：只到仓/能力层级
    projections/
      <change-name>/
        projection-map.md          # 上游基线到各仓 OpenSpec 的映射
        frontend-handoff.md
        backend-handoff.md
        contract.md                # API / event / data contract
  coordination/
    changes/
    architecture-decisions/
    training-assets/
    repo-map.md
    domain-glossary.md

  frontend-repo/
    openspec/
      project.md
      specs/
      changes/

  backend-repo/
    openspec/
      project.md
      specs/
      changes/
```

关键约束：

- `workspace-root/speckit/.specify/` 是上游基线，不直接绑定某个仓的代码实现。
- `workspace-root/speckit/projections/` 是投影层，专门把大规格拆给各仓。
- `frontend-repo/openspec/`、`backend-repo/openspec/` 是代码级事实源，只记录本仓行为。
- 大工作区不维护 OpenSpec living specs，避免出现“总部也有一份当前行为事实”的双源问题。

---

## 3. 工具职责

| 工具 | 放在哪里 | 写什么 | 不写什么 |
|------|----------|--------|----------|
| SpecKit | 大工作区 `speckit/.specify/` | 项目宪法、领域目标、跨仓边界、上游行为规格、架构计划、仓级任务 | 具体代码任务、仓内 delta spec、每次提交历史 |
| OpenSpec | 各代码仓 `openspec/` | 本仓 proposal、tasks、delta spec、verify/sync/archive 后的 living spec | 上游业务叙事、跨仓总方案、对端实现细节 |
| coordination | 大工作区 `coordination/` | ADR、经验、术语、跨仓变更状态 | 可执行规格的唯一事实源 |

判断一条信息放哪里：

- 如果它回答“这个项目部分为什么存在、边界是什么、哪些原则不能破”，放 SpecKit。
- 如果它回答“这个仓这次改什么行为、改哪些任务、完成后当前事实是什么”，放 OpenSpec。
- 如果它回答“这次取舍为什么这么做、以后避什么坑”，放 coordination。

---

## 4. 标准流程

### 4.1 阶段一：大工作区扫描与建基

执行者：Owner / TL + AI

目标：针对一个项目部分建立可复用的大文档，而不是直接派发代码任务。

输入：

- 原始需求或项目目标。
- 相关代码仓路径。
- 已有 README、接口文档、历史 OpenSpec specs、线上约束。

动作：

1. 在大工作区指定本轮范围：例如 `订单支付链路`、`医生端问诊流程`、`账号权限体系`。
2. 让 AI 扫描相关仓的代码入口、已有 specs、接口定义、配置和测试。
3. 运行 SpecKit 建基链路：

   ```text
   /speckit.constitution  # 只在首次建立或原则变化时执行
   /speckit.specify       # 生成项目部分的大规格
   /speckit.clarify       # 澄清模糊需求
   /speckit.plan          # 形成架构/接口/仓职责计划
   /speckit.tasks         # 拆到仓级或能力级任务
   /speckit.analyze       # 检查规格、计划、任务矛盾
   /speckit.checklist     # 验证需求质量
   ```

4. Owner/TL 审核 SpecKit 产物，只确认三件事：
   - 目标和非目标是否正确；
   - 跨仓边界和接口契约是否可执行；
   - 仓级任务是否足以派发给前后端。

建基完成门禁：

- [ ] `constitution.md` 中的 MUST 规则没有争议。
- [ ] `spec.md` 覆盖本轮项目部分的关键行为和非功能约束。
- [ ] `plan.md` 写清仓职责、接口契约、迁移/兼容策略。
- [ ] `tasks.md` 只拆到仓级/能力级，没有进入代码细节。
- [ ] `analyze` 无 CRITICAL。

### 4.2 阶段二：上游基线投影

执行者：TL + AI

目标：把大文档拆成各代码仓可直接消费的小文档输入。

在 `speckit/projections/<change-name>/` 生成：

```text
projection-map.md
contract.md
frontend-handoff.md
backend-handoff.md
```

`projection-map.md` 必须写清：

| 字段 | 说明 |
|------|------|
| Upstream Spec | 关联的 `.specify/specs/<id>/spec.md` |
| Upstream Plan | 关联的 `.specify/specs/<id>/plan.md` |
| Frontend Change | 前端应创建的 OpenSpec change 名 |
| Backend Change | 后端应创建的 OpenSpec change 名 |
| Shared Contract | API / Event / Data contract 文件 |
| Non-goals | 本轮各仓都不得扩展的边界 |

投影规则：

- 上游 `spec.md` 的领域行为，拆成各仓自己的 delta spec 候选。
- 上游 `plan.md` 的接口/事件/数据约束，落到 `contract.md`。
- 上游 `tasks.md` 的仓级任务，落到各仓 `handoff.md`。
- 上游 constitution 的 MUST，落到各仓 OpenSpec proposal 的约束段，必要时同步进 `openspec/project.md`。

### 4.3 阶段三：小工作区 OpenSpec 开发

执行者：各仓 Builder + AI

每个代码仓独立执行：

1. 创建 OpenSpec change。

   ```text
   openspec new <change-name>
   ```

2. 将对应 `handoff.md` 放入本仓 change 目录，并引用上游文件路径。
3. 做 Baseline Refresh：

   ```text
   openspec list --json
   openspec status --change "<change-name>" --json
   ```

4. 基于 handoff 生成本仓：
   - `proposal.md`：只写本仓要达成的行为变化。
   - `design.md`：只写本仓实现设计和必要的契约引用。
   - `tasks.md`：拆到可编码任务。
   - `specs/<capability>/spec.md` delta：写 ADDED/MODIFIED/REMOVED 行为。
5. 执行实现与测试。
6. 运行 verify/sync/archive，让本仓 `openspec/specs/` 成为当前事实。

小工作区禁止事项：

- 不得改写上游 SpecKit 基线来绕过本仓实现难点。
- 不得自行改变 `contract.md` 中的跨仓契约。
- 不得把完整业务背景复制进本仓 spec。
- 不得把对端职责写成本仓 Requirement。

### 4.4 阶段四：回流与沉淀

执行者：Owner / TL + AI

所有参与仓完成后，大工作区做一次回流：

1. 检查各仓 OpenSpec archive 后的 living specs 是否仍符合上游基线。
2. 若实现中出现契约变化，先更新 `contract.md`，再决定是否需要重新跑 SpecKit `analyze`。
3. 将关键技术取舍写入 ADR。
4. 将可复用经验写入 training-assets。
5. 在 `projection-map.md` 标记投影完成状态。

---

## 5. 什么时候重新使用 SpecKit

SpecKit 不是“一次性迁移工具”，也不是“每次小需求都要跑的仪式”。它在这些情况重新激活：

| 触发情况 | 使用方式 |
|----------|----------|
| 新增一个项目部分或能力域 | 新建 `.specify/specs/<id>/` 并跑 specify/clarify/plan/tasks |
| 现有大规格和真实代码明显不一致 | 先读各仓 OpenSpec living specs，再跑 analyze/clarify |
| 跨仓契约需要重新划边界 | 更新 plan 和 projections，再重新投影 |
| constitution 的 MUST 规则变化 | 更新 constitution，并同步影响到各仓 project/rules |
| 多次 OpenSpec change 都卡在同一类需求歧义 | 回到上游 SpecKit 澄清，不在各仓重复争论 |

不需要重新使用 SpecKit：

- 单仓 bugfix。
- 只增加一个字段且契约含义明确。
- UI 文案、样式、日志等无领域行为变化。
- 已有上游基线足够清楚，只是在某仓继续迭代。

---

## 6. 分级执行

| 等级 | 例子 | 大工作区动作 | 小工作区动作 |
|------|------|--------------|--------------|
| S | 文案、日志、小样式 | 不使用 SpecKit | 可不使用 OpenSpec，按团队规则提交 |
| M 单仓 | 单仓新增明确行为 | 可引用既有 SpecKit 基线 | 最小 OpenSpec change |
| M 跨仓 | 接口增加字段、前后端联动 | 写 projection，可不新建 SpecKit spec | 各仓 OpenSpec change |
| L 项目部分 | 新业务链路、状态机、权限/支付/数据一致性 | 必须跑 SpecKit 建基 + 投影 | 各仓完整 OpenSpec change |
| XL 新系统 | 多服务/多端从 0 到 1 | 分多个 SpecKit 项目部分建基 | 分阶段 OpenSpec 落地 |

---

## 7. Done 定义

v3.61 的完成不是“大文档写完”，而是上游和下游闭环：

- [ ] 大工作区 SpecKit 基线通过 review，且 `analyze` 无 CRITICAL。
- [ ] `projection-map.md` 明确每个仓要创建的 OpenSpec change。
- [ ] `contract.md` 被所有参与仓引用，且没有未解决冲突。
- [ ] 各仓 OpenSpec change 已完成 verify/sync/archive。
- [ ] 各仓测试通过，代码与 specs 在同一提交或同一 PR 中。
- [ ] 大工作区完成回流，必要 ADR/经验已沉淀。

---

## 8. v3.61 核心原则

1. **一个上游，多个下游**：项目级事实先在 SpecKit 建基，再投影到各仓 OpenSpec。
2. **大文档不进代码仓**：代码仓只保留本仓可执行规格。
3. **小文档不重复大背景**：OpenSpec change 引用上游，不复制上游。
4. **投影不是迁移**：SpecKit 基线持续存在，OpenSpec 负责落地和演进。
5. **规格随代码闭环**：最终的代码级当前事实必须回到各仓 `openspec/specs/`。

