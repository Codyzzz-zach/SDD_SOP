# OpenSpec 操作手册

## 1. OpenSpec 是什么

OpenSpec 是由 Fission.AI 开发的 AI 原生规格驱动开发（Spec-Driven Development）框架。它通过结构化的制品（Artifact）和依赖图（DAG），让 AI 编码助手在实施变更前先完成"想清楚"的过程——先写提案、再写规格、再做设计、最后拆任务，确保每次变更都有据可循。

**核心价值：**
- AI 不再直接写代码，而是先产出结构化的思考文档
- 每次变更（Change）自包含，可追溯、可归档
- 规格即合约，实现可验证
- 增量式规格（Delta Spec）让变更影响范围清晰可控

**安装：**
```bash
npm install -g @fission-ai/openspec
```

---

## 2. 核心概念

### 2.1 Change（变更）

Change 是 OpenSpec 的工作单元，所有制品都围绕一个 Change 组织。每个 Change 存储在独立目录中：

```
openspec/changes/<change-name>/
├── .openspec.yaml    # 变更元数据（自动生成，勿手动修改）
├── proposal.md       # 为什么做（Why）
├── specs/            # 做什么（What）— 增量规格
│   └── <capability>/
│       └── spec.md
├── design.md         # 怎么做（How）
└── tasks.md          # 实施步骤（When）
```

### 2.2 Artifact（制品）

Artifact 是 Change 中的结构化文档，按依赖顺序生成：

```
proposal → specs → design → tasks
```

| 制品 | 用途 | 依赖 |
|------|------|------|
| proposal | 描述变更的原因和影响范围 | 无 |
| specs | 以 WHEN/THEN/AND 格式定义可测试的需求 | proposal |
| design | 技术决策、方案选型、非目标 | proposal, specs |
| tasks | 实施清单，带复选框 | proposal, specs, design |

### 2.3 Schema（模式）

Schema 定义了工作流中包含哪些制品及其依赖关系。当前默认模式为 `spec-driven`，即上述四制品流程。

在 `openspec/config.yaml` 中指定：

```yaml
schema: spec-driven
```

### 2.4 Main Spec（主规格）

主规格位于 `openspec/specs/<capability>/spec.md`，描述系统当前行为的真实来源（Source of Truth）。每个 capability 目录下的 `spec.md` 记录该能力的完整需求。

```
openspec/specs/
├── user-auth/
│   └── spec.md       # 用户认证能力的完整规格
├── data-export/
│   └── spec.md       # 数据导出能力的完整规格
└── ...
```

### 2.5 Delta Spec（增量规格）

Change 中的 specs 是增量规格，用标记描述对主规格的修改：

- **ADDED** — 新增需求
- **MODIFIED** — 修改已有需求
- **REMOVED** — 删除需求
- **RENAMED** — 重命名需求

归档时，Delta Spec 会同步（Sync）回主规格，保持主规格始终反映最新状态。

### 2.6 config.yaml

项目级配置文件，位于 `openspec/config.yaml`：

```yaml
schema: spec-driven

# 项目上下文（可选）— 写给 AI 的背景信息
context: |
  Tech stack: TypeScript, React, Node.js
  We use conventional commits
  Domain: e-commerce platform

# 每个制品的自定义规则（可选）
rules:
  proposal:
    - Keep proposals under 500 words
    - Always include a "Non-goals" section
  tasks:
    - Break tasks into chunks of max 2 hours
```

| 字段 | 用途 |
|------|------|
| `schema` | 选择工作流模式（默认 `spec-driven`） |
| `context` | 项目背景信息，AI 创建制品时参考（不会写入制品文件） |
| `rules` | 每个制品类型的自定义规则，AI 创建制品时遵守（不会写入制品文件） |

**重要：** `context` 和 `rules` 是给 AI 的约束条件，不会出现在生成的制品文件中。

---

## 3. 目录结构总览

```
openspec/
├── config.yaml                          # 项目配置
├── specs/                               # 主规格（系统当前行为的真实来源）
│   └── <capability>/
│       └── spec.md
├── changes/                             # 活跃变更
│   └── <change-name>/
│       ├── .openspec.yaml
│       ├── proposal.md
│       ├── specs/
│       │   └── <capability>/
│       │       └── spec.md              # 增量规格
│       ├── design.md
│       └── tasks.md
└── changes/
    └── archive/                         # 已归档变更
        └── YYYY-MM-DD-<change-name>/
```

---

## 4. 命令详解

### 4.1 `/opsx-new` — 新建变更（逐步模式）

**用途：** 创建一个新的 Change，展示第一个制品的模板后暂停，等待用户确认。

**流程：**
1. 运行 `openspec new change "<name>"` 创建目录
2. 运行 `openspec status --change "<name>" --json` 查看制品状态
3. 展示第一个 `ready` 状态制品的模板
4. 停下，等待用户继续

**适用场景：** 想逐步控制每个制品的生成过程。

---

### 4.2 `/opsx-continue` — 继续变更

**用途：** 继续一个已有的 Change，生成下一个就绪的制品。

**流程：**
1. 检查变更状态，找到下一个依赖已满足的制品
2. 获取制品指令（`openspec instructions <artifact-id> --change "<name>" --json`）
3. 读取已完成的依赖制品作为上下文
4. 按模板生成制品
5. 重复直到所有 `applyRequires` 制品完成

**适用场景：** 之前用 `/opsx-new` 创建了变更但没完成，现在继续。

---

### 4.3 `/opsx-ff` — 快速前进

**用途：** 一次性生成所有实施所需的制品，不逐步暂停。

**流程：** 与 `/opsx-continue` 相同，但不暂停，连续生成直到所有 `applyRequires` 制品完成。

**适用场景：** 对变更方向很确定，想快速生成所有制品。

---

### 4.4 `/opsx-propose` — 一键提议

**用途：** 创建变更 + 生成所有制品，一步到位。这是最常用的启动命令。

**流程：**
1. 如果没有提供名称，询问用户想做什么
2. 从描述推导 kebab-case 名称（如 "add user auth" → `add-user-auth`）
3. 创建变更目录
4. 按依赖顺序生成所有制品
5. 显示最终状态

**适用场景：** 已有明确想法，想一步完成从提案到任务的全部制品。

**示例：**
```
/opsx-propose add-user-auth
/opsx-propose 给导出功能加上CSV格式支持
```

---

### 4.5 `/opsx-apply` — 实施任务

**用途：** 按照 tasks.md 中的清单逐项实施代码变更。

**流程：**
1. 读取变更状态和上下文文件（`contextFiles`）
2. 读取所有制品（proposal, specs, design, tasks）作为实施依据
3. 逐项实施任务：
   - 宣布当前任务
   - 编写代码
   - 在 tasks.md 中勾选 `- [ ]` → `- [x]`
4. 所有任务完成后提示归档

**适用场景：** 制品已全部生成，开始写代码。

---

### 4.6 `/opsx-verify` — 验证实施

**用途：** 验证代码实现是否与制品（规格、设计、任务）一致。

**三个维度：**

| 维度 | 检查内容 | 问题级别 |
|------|----------|----------|
| Completeness | 任务完成度、需求覆盖 | CRITICAL |
| Correctness | 需求实现映射、场景覆盖 | WARNING |
| Coherence | 设计遵循度、代码模式一致性 | SUGGESTION |

**流程：**
1. 读取所有制品
2. 检查 tasks.md 中未勾选的任务 → CRITICAL
3. 检查 Delta Spec 中的需求是否有对应实现 → CRITICAL
4. 检查实现是否偏离规格 → WARNING
5. 检查实现是否遵循设计决策 → WARNING
6. 检查代码模式一致性 → SUGGESTION
7. 生成验证报告

**适用场景：** 实施完成后、归档前，做最终检查。

---

### 4.7 `/opsx-sync` — 同步规格

**用途：** 将 Change 中的 Delta Spec 合并回主规格。

**合并策略：**

| Delta 标记 | 合并行为 |
|------------|----------|
| ADDED | 在主规格中新增对应需求 |
| MODIFIED | 替换主规格中对应需求的内容 |
| REMOVED | 从主规格中删除对应需求 |
| RENAMED | 重命名主规格中的需求 |

**流程：**
1. 读取 Delta Spec 和主规格
2. 分析变更内容
3. 展示合并预览
4. 确认后执行合并
5. 更新主规格文件

**适用场景：** 变更完成并验证后，将增量规格同步回主规格。通常在归档时自动触发。

---

### 4.8 `/opsx-archive` — 归档变更

**用途：** 将已完成的 Change 移至归档目录，可选同步 Delta Spec。

**流程：**
1. 检查制品完成状态（未完成则警告）
2. 检查任务完成状态（未完成则警告）
3. 评估 Delta Spec 同步状态，提示用户选择：
   - 同步后归档（推荐）
   - 直接归档不同步
4. 移动目录：`openspec/changes/<name>` → `openspec/changes/archive/YYYY-MM-DD-<name>`
5. 显示归档摘要

**适用场景：** 变更已实施并验证，归档保留决策记录。

---

### 4.9 `/opsx-bulk-archive` — 批量归档

**用途：** 一次性归档多个已完成的 Change。

**功能：**
- 列出所有活跃变更供选择
- 冲突检测（同名归档目录已存在）
- 批量执行归档流程
- 汇总报告

**适用场景：** 有多个已完成的变更需要清理。

---

### 4.10 `/opsx-explore` — 探索模式

**用途：** 纯思考模式，不修改任何代码。用于在实施前理清问题。

**特点：**
- 只读操作，不修改代码或制品
- 可以画 ASCII 图辅助理解
- 产出思考笔记，不生成正式制品
- 适合复杂问题的前期调研

**适用场景：**
- 不确定如何实现某个功能
- 需要理解现有代码结构
- 在正式提议前做可行性分析

---

### 4.11 `/opsx-onboard` — 引导入门

**用途：** 带领新用户完成一次完整的 OpenSpec 工作流循环（约 15-20 分钟）。

**11 个阶段：**

| 阶段 | 内容 |
|------|------|
| 1. Welcome | 介绍流程概览 |
| 2. Task Selection | 扫描代码库，推荐小任务 |
| 3. Explore Demo | 演示探索模式 |
| 4. Create Change | 创建变更目录 |
| 5. Proposal | 起草并保存提案 |
| 6. Specs | 编写可测试的需求 |
| 7. Design | 记录技术决策 |
| 8. Tasks | 拆分实施清单 |
| 9. Apply | 逐项实施 |
| 10. Archive | 归档变更 |
| 11. Recap | 总结与命令参考 |

**适用场景：** 第一次使用 OpenSpec，想通过实际操作学习工作流。

---

## 5. 工作流模式

### 5.1 标准流程（逐步控制）

```
/opsx-new <name>     → 创建变更
/opsx-continue       → 逐个生成制品（每步暂停确认）
/opsx-apply <name>   → 实施任务
/opsx-verify <name>  → 验证实施
/opsx-archive <name> → 归档
```

### 5.2 快速路径（一步到位）

```
/opsx-propose <name> → 创建变更 + 生成所有制品
/opsx-apply <name>   → 实施任务
/opsx-archive <name> → 归档
```

### 5.3 探索先行

```
/opsx-explore        → 先思考问题
/opsx-propose <name> → 确定方向后一键提议
/opsx-apply <name>   → 实施
/opsx-archive <name> → 归档
```

---

## 6. CLI 命令参考

OpenSpec CLI 是底层工具，OPSX 命令在 CLI 之上封装了 AI 驱动的工作流。

| CLI 命令 | 用途 |
|----------|------|
| `openspec --version` | 查看版本 |
| `openspec new change "<name>"` | 创建变更目录 |
| `openspec status --change "<name>"` | 查看变更状态 |
| `openspec status --change "<name>" --json` | 查看变更状态（JSON） |
| `openspec instructions <artifact> --change "<name>"` | 获取制品指令 |
| `openspec instructions <artifact> --change "<name>" --json` | 获取制品指令（JSON） |
| `openspec list --json` | 列出所有变更 |
| `openspec archive "<name>"` | 归档变更 |

---

## 7. 制品模板

### 7.1 proposal.md

```markdown
## Why
[1-2 句话说明问题/机会]

## What Changes
- [变更要点]

## Capabilities

### New Capabilities
- `<capability-name>`: [简要描述]

### Modified Capabilities
<!-- 如果修改了已有行为 -->

## Impact
- `src/path/to/file.ts`: [变更内容]
```

### 7.2 specs/<capability>/spec.md（Delta Spec）

```markdown
## ADDED Requirements

### Requirement: <名称>

<需求描述>

#### Scenario: <场景名>
- **WHEN** <触发条件>
- **THEN** <预期结果>
- **AND** <附加结果>

## MODIFIED Requirements

### Requirement: <已有需求名称>

<修改后的内容>

## REMOVED Requirements

### Requirement: <要删除的需求名称>
```

### 7.3 design.md

```markdown
## Context
[当前状态简述]

## Goals / Non-Goals

**Goals:**
- [要达成的目标]

**Non-Goals:**
- [明确排除的范围]

## Decisions

### Decision 1: <关键决策>
[方案说明和理由]
```

### 7.4 tasks.md

```markdown
## 1. <类别或文件>

- [ ] 1.1 <具体任务>
- [ ] 1.2 <具体任务>

## 2. Verify

- [ ] 2.1 <验证步骤>
```

---

## 8. 与 AISDD-SOP 的关系

OpenSpec 是 AISDD-SOP 方法论的落地工具：

| AISDD-SOP 概念 | OpenSpec 对应 |
|-----------------|---------------|
| 需求分析 | proposal.md |
| 规格定义 | specs/ (Delta Spec → Main Spec) |
| 技术设计 | design.md |
| 任务拆分 | tasks.md |
| 实施验证 | /opsx-verify |
| 变更归档 | /opsx-archive |

OpenSpec 将 AISDD-SOP 的文档流程结构化和自动化，通过 AI 驱动的制品生成和依赖管理，让规格驱动开发不再是手工负担。

---

## 9. 常见问题

**Q: config.yaml 中的 context 和 rules 会出现在生成的制品中吗？**
A: 不会。它们是给 AI 的约束条件，指导 AI 如何生成制品，但不会写入制品文件。

**Q: Delta Spec 和 Main Spec 的关系是什么？**
A: Delta Spec 是 Change 中的增量修改，描述"这次变更对规格做了什么"。归档时通过 Sync 合并回 Main Spec，保持主规格始终最新。

**Q: 可以跳过某些制品吗？**
A: 取决于 schema 的 `apply.requires` 配置。在 `spec-driven` 模式下，tasks 是实施的前提，而 tasks 依赖其他制品，所以通常需要按顺序生成全部制品。

**Q: 归档后还能查看变更内容吗？**
A: 可以。归档只是移动到 `openspec/changes/archive/` 目录，所有文件完整保留，可随时查阅历史决策。

**Q: 如果变更名称已存在怎么办？**
A: `/opsx-propose` 会提示用户选择继续已有变更或创建新变更。
