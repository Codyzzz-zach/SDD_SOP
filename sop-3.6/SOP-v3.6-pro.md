# SOP v3.6 — Pro 轨道

> **适用场景**：从零到一构建新系统（新项目、新工作区、新服务）
> **设计目标**：重工具搭基，轻工具迭代 — SpecKit 建立根基，OpenSpec 管理变更
> **前置条件**：已安装 `specify-cli`（`pip install specify-cli`）和 `@fission-ai/openspec`（`npm install -g @fission-ai/openspec`）

---

## §0 适用边界

| 条件 | 判定 |
|------|------|
| 新项目，无已有代码和规格 | ✅ Pro |
| 已有项目，但规格严重缺失需要重建 | ✅ Pro（从 Foundation 阶段开始） |
| 已有项目，做功能迭代 | ❌ 用 Flash |
| 单仓小功能修复 | ❌ 用 Flash |

**核心判断**：是否需要"定义不可违背原则"和"从零建立规格"？是 → Pro。

---

## §1 大工作区搭建

### §1.1 物理结构

```
<workspace-root>/
├── AGENTS.md                          # AI 协作规则
├── coordination/                      # 跨仓协调
│   ├── mvp-coordination.md            # MVP 协调单
│   └── migration-manifest.md          # SpecKit→OpenSpec 迁移清单
├── .specify/                          # [Foundation 阶段可写] SpecKit 规格体系
│   ├── constitution.md                # 项目宪法
│   └── specs/                         # 规格文件
├── openspec/                          # [Iteration 阶段可写] OpenSpec 变更管理
│   ├── config.yaml                    # 项目配置（含宪法投影 rules）
│   ├── specs/                         # 主规格（迁移后从 SpecKit 转换而来）
│   │   └── <capability>/
│   │       └── spec.md
│   └── changes/                       # 变更容器
│       └── <change-name>/
├── <repo-a>/                          # 仓 A
├── <repo-b>/                          # 仓 B
└── ...
```

### §1.2 AGENTS.md

AGENTS.md 是 AI 编码助手的协作规则文件。Pro 轨道需增加工具生命周期规则：

```markdown
## 工具生命周期

### .specify/（SpecKit）
- Foundation 阶段：可写，用于建立规格和宪法
- Iteration 阶段：只读，作为历史参考和宪法来源
- 回退时：临时可写，完成后重新标记只读

### openspec/（OpenSpec）
- Foundation 阶段：仅预初始化骨架，specs 为空
- Iteration 阶段：可写，用于日常变更管理

### 宪法持续生效
- 所有 OpenSpec Change 必须遵守 config.yaml rules 中的宪法投影
- 宪法原文见 .specify/constitution.md（只读参考）
```

### §1.3 角色映射

| 角色 | Foundation 阶段 | Iteration 阶段 |
|------|----------------|----------------|
| PM | 审批 constitution、确认 clarify 结果 | 审批 proposal |
| TL | 执行 SpecKit 命令、协调迁移 | 执行 OpenSpec 命令、归档 |
| Dev | 按 SpecKit tasks 实施 | 按 OpenSpec tasks 实施 |
| QA | SpecKit analyze + checklist | OpenSpec verify |
| AI | SpecKit 全流程辅助 | OpenSpec 全流程辅助 |

---

## §2 仓内双工具初始化

每个新仓在创建时需初始化两套工具。**顺序很重要**：先 SpecKit，后 OpenSpec。

### §2.1 SpecKit 初始化（Foundation 核心）

按以下顺序执行 SpecKit 命令：

```
1. /speckit.constitution   → 建立项目宪法（不可违背原则）
2. /speckit.specify        → 生成初始规格（基于宪法和需求）
3. /speckit.clarify        → 交互式澄清模糊需求（5问消歧）
4. /speckit.plan           → 生成实施计划
5. /speckit.tasks          → 拆分实施任务
6. /speckit.analyze        → 跨制品一致性检查
7. /speckit.checklist      → 需求质量验证
```

**关键产出**：
- `.specify/constitution.md` — 项目宪法
- `.specify/specs/` — 完整规格体系
- 通过 analyze 和 checklist 的零 CRITICAL 验证

### §2.2 OpenSpec 预初始化（仅骨架）

在 SpecKit Foundation 完成前，OpenSpec 只创建骨架：

```bash
# 初始化 OpenSpec 目录结构
mkdir -p openspec/specs openspec/changes

# 创建 config.yaml（含宪法投影）
cat > openspec/config.yaml << 'EOF'
schema: spec-driven

context: |
  [从 SpecKit constitution 中提取的项目上下文]

rules:
  proposal:
    [从 SpecKit constitution MUST 规则投影而来]
EOF
```

**注意**：此时 `openspec/specs/` 为空，主规格将在迁移阶段从 SpecKit 转换。

---

## §3 Foundation 阶段：用 SpecKit 搭建规格骨架

### §3.1 创建 MVP 协调单

在大工作区层面创建协调单：

```markdown
# MVP 协调单

## 目标
[MVP 要达成的核心目标]

## 仓分工
| 仓 | 职责 | 优先级 |
|----|------|--------|
| repo-a | [职责] | P0 |
| repo-b | [职责] | P1 |

## 依赖关系
[仓之间的依赖]

## 里程碑
- [ ] M1: [里程碑1]
- [ ] M2: [里程碑2]
```

### §3.2 SpecKit 规格生成

按 §2.1 的顺序在每个仓中执行 SpecKit 命令。

**重点**：
- `constitution` 必须在 `specify` 之前完成
- `clarify` 必须在 `plan` 之前完成
- `analyze` 和 `checklist` 是质量门禁，不通过不进入实现

### §3.3 SpecKit 实现与验证

```
1. /speckit.implement      → 按 tasks 实施代码
2. /speckit.analyze        → 实现后再次检查一致性
3. /speckit.checklist      → 验证需求覆盖
```

### §3.4 Foundation 完成判定

Foundation 阶段完成的条件：

- [ ] SpecKit `analyze` 报告零 CRITICAL
- [ ] SpecKit `checklist` 核心需求全部通过
- [ ] 至少一个功能已实现并通过测试
- [ ] 项目 Owner 确认规格稳定
- [ ] MVP 协调单中 M1 里程碑完成

---

## §4 Transition 阶段：SpecKit → OpenSpec 迁移

> 详细技术规范见 [dual-tool-bridge.md](dual-tool-bridge.md)

### §4.1 触发条件

Foundation 完成判定全部满足后，由 TL 发起迁移。

### §4.2 迁移流程

```
Step 1: 标记 .specify/ 为只读
        → AGENTS.md 声明 .specify/ Foundation 只读
        → 添加 .specify/.migration-lock 文件

Step 2: 转换规格
        → SpecKit spec → OpenSpec main spec
        → 按 capability 重新组织
        → 保留行为需求（WHEN/THEN），剔除实现细节

Step 3: 投影宪法
        → constitution MUST → config.yaml rules
        → constitution SHOULD → AGENTS.md 引用段落

Step 4: 激活 OpenSpec
        → 确认 config.yaml schema: spec-driven
        → 确认 main specs 已就位
        → 创建第一个 Change 做试运行

Step 5: 验证迁移
        → 对比迁移前后规格覆盖率
        → 确认宪法规则在 config.yaml/AGENTS.md 中生效
```

### §4.3 迁移清单

使用 `templates.md` 中的"SpecKit→OpenSpec 迁移清单"模板，记录：
- 规格映射关系（SpecKit spec → OpenSpec capability）
- 宪法投影结果
- 迁移验证结果

---

## §5 Iteration 阶段：用 OpenSpec 管理日常变更

### §5.1 日常工作流

```
/opsx-propose <name>   → 创建变更 + 生成制品
/opsx-apply <name>     → 实施任务
/opsx-verify <name>    → 验证实施
/opsx-archive <name>   → 归档（含 Delta Spec 同步）
```

### §5.2 宪法持续生效

迁移后，SpecKit 宪法通过两种机制持续生效：

1. **config.yaml rules** — MUST 级规则，AI 在生成制品时自动遵守
2. **AGENTS.md 引用** — SHOULD 级规则，AI 在编码时参考

**重要**：每个 OpenSpec Change 的 proposal 和 design 必须符合 config.yaml rules 中的宪法投影。违反宪法的 Change 不应被创建。

### §5.3 SpecKit 参考权

Iteration 阶段，.specify/ 目录为只读，但可以：
- 在 design.md 中引用 `.specify/constitution.md` 作为决策依据
- 在 verify 时参考 `.specify/specs/` 中的原始规格做一致性检查
- 在 clarify 需求时参考 SpecKit 的澄清记录

### §5.4 回退条件

以下情况需要重新激活 SpecKit：

| 触发条件 | 动作 |
|----------|------|
| 需要定义全新能力域 | 重新启动 SpecKit specify + clarify |
| 需要修改宪法（MUST 级规则变更） | 重新启动 SpecKit constitution |
| 基础规格需要重新澄清 | 重新启动 SpecKit clarify |
| analyze 检测到跨制品矛盾 | 重新启动 SpecKit analyze |

回退流程：
1. 解除 .specify/ 只读标记
2. 执行需要的 SpecKit 命令
3. 更新宪法投影（config.yaml rules 和 AGENTS.md）
4. 重新标记 .specify/ 为只读
5. 在 OpenSpec 中创建 Change 反映新增/修改的规格

---

## §6 Pro/Flash 切换

### §6.1 切换判定

| 当前轨道 | 条件 | 切换到 |
|----------|------|--------|
| Pro | MVP 已交付，进入稳定迭代期 | Flash |
| Flash | 发现基础规格严重缺失 | Pro（从 Foundation 开始） |

### §6.2 工具生命周期总览

```
┌─────────────────────────────────────────────────────────────┐
│                    Pro 轨道工具生命周期                        │
│                                                             │
│  Foundation          Transition         Iteration           │
│  ┌──────────┐       ┌──────────┐       ┌──────────┐       │
│  │ SpecKit  │──────→│  迁移    │──────→│ OpenSpec │       │
│  │ 可写     │       │  转换规格 │       │ 可写     │       │
│  │          │       │  投影宪法 │       │          │       │
│  │ OpenSpec │       │          │       │ SpecKit  │       │
│  │ 仅骨架   │       │          │       │ 只读参考 │       │
│  └──────────┘       └──────────┘       └──────────┘       │
│                                                             │
│  回退条件：新能力域 / 宪法变更 / 规格澄清 / 跨制品矛盾          │
└─────────────────────────────────────────────────────────────┘
```

---

## §7 总结

### Pro 轨道三阶段对比

| 维度 | Foundation | Transition | Iteration |
|------|-----------|------------|-----------|
| 主工具 | SpecKit | 手动迁移 | OpenSpec |
| .specify/ | 可写 | 只读化 | 只读参考 |
| openspec/ | 仅骨架 | 填充规格 | 完全活跃 |
| 宪法来源 | constitution.md | 投影中 | config.yaml rules |
| 变更管理 | SpecKit tasks | — | OpenSpec Change |
| 质量保障 | analyze + checklist | 迁移验证 | verify |

### Flash vs Pro 工具分工

| 维度 | Flash | Pro |
|------|-------|-----|
| SDD 工具 | OpenSpec | SpecKit + OpenSpec |
| 建基工具 | 无（已有规格） | SpecKit |
| 迭代工具 | OpenSpec | OpenSpec |
| 宪法 | 无（或从已有项目继承） | SpecKit constitution → config.yaml rules |
| 适用阶段 | 1→N | 0→1→N |
