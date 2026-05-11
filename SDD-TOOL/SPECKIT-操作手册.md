# Spec Kit 完整操作手册

> 版本：0.8.8.dev0 | 方法论：Spec-Driven Development (SDD) | 维护方：GitHub

---

## 目录

1. [安装与环境准备](#1-安装与环境准备)
2. [项目初始化](#2-项目初始化)
3. [核心工作流：SDD 命令链](#3-核心工作流sdd-命令链)
   - 3.1 [constitution — 建立项目宪法](#31-constitution--建立项目宪法)
   - 3.2 [specify — 创建功能规格](#32-specify--创建功能规格)
   - 3.3 [clarify — 澄清规格模糊点](#33-clarify--澄清规格模糊点)
   - 3.4 [plan — 生成实现计划](#34-plan--生成实现计划)
   - 3.5 [tasks — 生成任务列表](#35-tasks--生成任务列表)
   - 3.6 [implement — 执行实现](#36-implement--执行实现)
   - 3.7 [analyze — 一致性分析](#37-analyze--一致性分析)
   - 3.8 [checklist — 生成质量检查清单](#38-checklist--生成质量检查清单)
   - 3.9 [taskstoissues — 任务转 GitHub Issues](#39-taskstoissues--任务转-github-issues)
4. [集成管理](#4-集成管理)
5. [扩展管理](#5-扩展管理)
6. [预设管理](#6-预设管理)
7. [工作流引擎](#7-工作流引擎)
8. [CLI 自管理](#8-cli-自管理)
9. [项目目录结构](#9-项目目录结构)
10. [模板体系](#10-模板体系)
11. [扩展钩子系统](#11-扩展钩子系统)
12. [完整实战示例](#12-完整实战示例)

---

## 1. 安装与环境准备

### 前置条件

- Python >= 3.11
- Git（可选，推荐）
- uv（推荐包管理器）或 pip

### 安装方式

```bash
# 方式一：uv 安装（推荐）
uv venv .venv                          # 创建虚拟环境
source .venv/bin/activate              # 激活
uv pip install -e .                    # 可编辑模式安装（开发用）
# 或
uv pip install specify-cli             # 从 PyPI 安装（发布版）

# 方式二：pip 安装
pip install specify-cli

# 方式三：从源码
git clone https://github.com/github/spec-kit.git
cd spec-kit
uv venv .venv && source .venv/bin/activate
uv pip install -e .
```

### 验证安装

```bash
specify --version        # 输出：specify 0.8.8.dev0
specify --help           # 查看所有命令
specify check            # 检查所需工具是否安装
```

---

## 2. 项目初始化

### 基本用法

```bash
# 交互式初始化（引导选择 AI 代理）
specify init my-project

# 在当前目录初始化
specify init .
specify init --here

# 指定 AI 代理
specify init my-project --integration claude
specify init my-project --integration copilot
specify init my-project --integration gemini
specify init my-project --integration codex
specify init my-project --integration windsurf
```

### 全部选项

| 选项 | 说明 |
|------|------|
| `PROJECT_NAME` | 项目目录名（使用 `.` 或 `--here` 表示当前目录） |
| `--integration <key>` | 指定 AI 代理集成（见下方支持的集成列表） |
| `--integration-options <opts>` | 传递给集成的选项，如 `--integration-options="--skills"` |
| `--script <type>` | 脚本类型：`sh`（Bash）或 `ps`（PowerShell） |
| `--ignore-agent-tools` | 跳过 AI 代理工具检查（如 Claude Code） |
| `--no-git` | 跳过 Git 仓库初始化 |
| `--here` | 在当前目录初始化（替代指定项目名） |
| `--force` | 配合 `--here` 使用，强制覆盖（跳过确认） |
| `--preset <id>` | 初始化时同时安装预设 |
| `--branch-numbering <strategy>` | 分支编号策略：`sequential`（001, 002...）或 `timestamp`（YYYYMMDD-HHMMSS） |
| `--ai <key>` | **已弃用**，请使用 `--integration` |
| `--ai-skills` | 以 Skills 模式安装（需配合 `--ai`） |

### 支持的 28+ 集成

| 类别 | 代理 |
|------|------|
| **Skills 模式**（`speckit-<name>/SKILL.md`） | claude, codex, cursor-agent, kimi, agy, junie, vibe, auggie, pi, opencode |
| **Markdown 模式**（`.md` 命令文件） | windsurf, forge, roo, bob, trae, shai, iflow, codebuddy, kilocode, qodercli, lingma, amp, generic |
| **TOML 模式** | gemini, tabnine |
| **YAML 模式** | goose |
| **特殊** | copilot（支持默认 `.agent.md` 模式和 `--skills` 模式） |

### 初始化做了什么

1. 检查所需工具是否安装（git 可选）
2. 交互选择 AI 代理集成（非交互模式默认 Copilot）
3. 下载模板（或使用 `--offline` 从内嵌资产安装，支持离线/企业环境）
4. 初始化 Git 仓库（除非 `--no-git`）
5. 安装 AI 代理集成命令文件
6. 创建 `.specify/` 目录结构

---

## 3. 核心工作流：SDD 命令链

SDD 的核心是一条严格有序的命令链。每个命令既是 AI 代理的斜杠命令（如 `/speckit.specify`），也是独立的工作流步骤。

### 命令执行顺序

```
/speckit.constitution  →  建立项目原则和开发准则
        ↓
/speckit.specify       →  从自然语言描述创建功能规格
        ↓
/speckit.clarify       →  （可选）澄清规格中的模糊点
        ↓
/speckit.plan          →  从规格生成技术实现计划
        ↓
/speckit.tasks         →  从计划生成可执行任务列表
        ↓
/speckit.implement     →  按任务列表执行实现
        ↓
/speckit.analyze       →  （可选）跨产物一致性分析
```

---

### 3.1 constitution — 建立项目宪法

**命令**：`/speckit.constitution`

**用途**：创建或更新项目宪法（`.specify/memory/constitution.md`），定义项目的核心原则、约束和治理规则。宪法是所有后续规格和计划的"最高法"——违反 MUST 原则的规格会被标记为 CRITICAL。

**执行流程**：

1. **加载现有宪法** — 识别所有 `[PLACEHOLDER]` 占位符
2. **收集/推导值** — 从用户输入或仓库上下文（README、文档）推导
3. **版本管理** — 语义化版本：
   - MAJOR：不兼容的原则删除或重定义
   - MINOR：新增原则或实质性扩展
   - PATCH：措辞澄清、修正
4. **一致性传播** — 检查并同步所有依赖模板：
   - `plan-template.md` 中的 Constitution Check 段
   - `spec-template.md` 中的范围/需求对齐
   - `tasks-template.md` 中的任务分类
   - 所有命令文件中的引用
5. **生成同步影响报告** — 版本变更、修改的原则、待更新的模板
6. **验证** — 无遗留占位符、版本正确、日期 ISO 格式、原则可测试

**宪法模板结构**：

```markdown
# [PROJECT_NAME] Constitution

## Core Principles
### I. [PRINCIPLE_1_NAME]        # 如：Library-First
[PRINCIPLE_1_DESCRIPTION]        # 非协商规则 + 理由

### II. [PRINCIPLE_2_NAME]       # 如：Test-First (NON-NEGOTIABLE)
[PRINCIPLE_2_DESCRIPTION]

## [Additional Constraints]      # 安全、性能标准等
## [Development Workflow]        # 评审流程、质量关卡等

## Governance                    # 宪法修正程序、合规审查
**Version**: X.Y.Z | **Ratified**: YYYY-MM-DD | **Last Amended**: YYYY-MM-DD
```

**交接命令**：完成后可交接给 `/speckit.specify` 开始功能规格

---

### 3.2 specify — 创建功能规格

**命令**：`/speckit.specify <功能描述>`

**用途**：将自然语言功能描述转化为结构化规格文档，自动管理分支和目录。

**执行流程**：

1. **生成短名称** — 从描述提取 2-4 词短名称（如 "用户认证" → `user-auth`）
2. **分支创建** — 通过 `before_specify` 钩子（git 扩展）自动创建语义分支
3. **创建规格目录** — 按编号策略创建 `specs/<NNN>-<short-name>/`
   - `sequential`：001, 002, 003...（超过 999 自动扩展）
   - `timestamp`：YYYYMMDD-HHMMSS
4. **复制规格模板** — `spec-template.md` → `specs/<NNN>-<name>/spec.md`
5. **填充规格内容**：
   - 提取关键概念：角色、动作、数据、约束
   - 生成用户场景和验收标准
   - 生成功能需求（每条必须可测试）
   - 定义成功标准（必须可度量、技术无关）
   - 识别关键实体
   - 不确定处标记 `[NEEDS CLARIFICATION]`（**最多 3 个**）
6. **规格质量验证** — 生成 `checklists/requirements.md` 并逐项检查：
   - 无实现细节泄漏
   - 需求可测试且无歧义
   - 成功标准可度量且技术无关
   - 所有验收场景已定义
7. **处理澄清** — 若有 `[NEEDS CLARIFICATION]` 标记，向用户展示选项表并等待选择
8. **报告完成** — 输出目录路径、规格文件路径、检查清单结果

**规格模板结构**（`spec-template.md`）：

```markdown
# Feature Specification: [FEATURE NAME]

## User Scenarios & Testing *(mandatory)*
### User Story 1 - [Title] (Priority: P1)
  - Why this priority / Independent Test / Acceptance Scenarios
### User Story 2 - [Title] (Priority: P2)
  ...
### Edge Cases

## Requirements *(mandatory)*
### Functional Requirements
  - FR-001: System MUST [capability]
  - FR-006: System MUST [NEEDS CLARIFICATION: ...]
### Key Entities

## Success Criteria *(mandatory)*
### Measurable Outcomes
  - SC-001: [Measurable metric, technology-agnostic]

## Assumptions
```

**关键规则**：
- 聚焦 **WHAT**（用户需要什么）和 **WHY**（为什么），**避免 HOW**（怎么实现）
- 面向业务干系人，非开发者
- `[NEEDS CLARIFICATION]` 最多 3 个，按影响排序：范围 > 安全/隐私 > 用户体验 > 技术细节
- 对有合理默认值的内容做知情猜测，记录在 Assumptions 段

**交接命令**：可交接给 `/speckit.clarify` 或 `/speckit.plan`

---

### 3.3 clarify — 澄清规格模糊点

**命令**：`/speckit.clarify`

**用途**：识别规格中欠明确区域，通过最多 5 个高度针对性的问题逐一澄清，并将答案回写规格。

**执行流程**：

1. **加载规格** — 运行前置脚本获取 `FEATURE_DIR` 和 `FEATURE_SPEC`
2. **结构化模糊扫描** — 按分类检查覆盖状态（Clear / Partial / Missing）：
   - 功能范围与行为
   - 领域与数据模型
   - 交互与 UX 流程
   - 非功能质量属性（性能、可扩展性、可靠性、安全、合规）
   - 集成与外部依赖
   - 边缘情况与失败处理
   - 约束与权衡
   - 术语一致性
   - 完成信号
3. **生成优先问题队列** — 最多 5 个，按 `(影响 × 不确定性)` 排序
4. **逐一提问** — 每次只问一个问题：
   - 多选题：推荐选项 + 选项表
   - 短答题：建议答案 + 理由
   - 用户可接受推荐（"yes"）或自定义
5. **增量回写** — 每接受一个答案立即更新规格：
   - 在 `## Clarifications > ### Session YYYY-MM-DD` 下记录 Q&A
   - 将澄清应用到对应段落（功能需求/用户故事/数据模型/成功标准/边缘情况）
6. **验证** — 每次写入后验证：无重复、无矛盾、术语一致
7. **报告** — 问题数、更新段、覆盖摘要、建议下一步

**交接命令**：完成后可交接给 `/speckit.plan`

---

### 3.4 plan — 生成实现计划

**命令**：`/speckit.plan [补充技术上下文]`

**用途**：从功能规格生成技术实现计划，包含技术选型、架构、数据模型、接口合约。

**执行流程**：

1. **Setup** — 运行前置脚本，获取 `FEATURE_SPEC`、`IMPL_PLAN`、`SPECS_DIR`、`BRANCH`
2. **加载上下文** — 读取规格和宪法
3. **填充技术上下文** — 语言/版本、依赖、存储、测试、平台、性能目标、约束、规模
4. **宪法检查** — 验证与宪法原则对齐，违反 MUST 则 ERROR
5. **Phase 0：大纲与研究**：
   - 提取所有 `NEEDS CLARIFICATION` → 研究任务
   - 派遣研究代理调研技术选项和最佳实践
   - 汇总到 `research.md`（决策 + 理由 + 备选方案）
6. **Phase 1：设计与合约**：
   - 从规格提取实体 → `data-model.md`（字段、关系、验证规则、状态转换）
   - 定义接口合约 → `contracts/`（API 端点、命令 schema、UI 合约等）
   - 生成快速验证指南 → `quickstart.md`
   - 更新代理上下文文件
7. **重新检查宪法** — 设计后再次验证
8. **报告** — 分支、计划路径、生成的产物

**计划模板结构**（`plan-template.md`）：

```markdown
# Implementation Plan: [FEATURE]

## Summary
## Technical Context
  - Language/Version, Dependencies, Storage, Testing, Platform, Performance, Constraints, Scale
## Constitution Check
  *GATE: Must pass before Phase 0*
## Project Structure
  - Documentation tree (specs/)
  - Source Code tree (src/, tests/, etc.)
## Complexity Tracking
  - 仅当宪法检查有违反需要论证时填写
```

**交接命令**：可交接给 `/speckit.tasks` 或 `/speckit.checklist`

---

### 3.5 tasks — 生成任务列表

**命令**：`/speckit.tasks`

**用途**：从实现计划和设计产物生成可执行、依赖有序的任务列表。

**执行流程**：

1. **Setup** — 运行前置脚本，获取 `FEATURE_DIR`、`TASKS_TEMPLATE`、`AVAILABLE_DOCS`
2. **加载设计文档**：
   - **必需**：`plan.md`、`spec.md`
   - **可选**：`data-model.md`、`contracts/`、`research.md`、`quickstart.md`
3. **执行任务生成工作流**：
   - 从 `plan.md` 提取技术栈、库、项目结构
   - 从 `spec.md` 提取用户故事及优先级（P1, P2, P3...）
   - 从 `data-model.md` 提取实体并映射到用户故事
   - 从 `contracts/` 映射接口合约到用户故事
   - 按用户故事组织任务（每个故事可独立实现和测试）
4. **生成 `tasks.md`**：
   - Phase 1：Setup（项目初始化）
   - Phase 2：Foundational（阻塞性前置条件，**必须完成后才能开始任何用户故事**）
   - Phase 3+：每个用户故事一个阶段（按优先级排序）
   - 最终 Phase：Polish & 跨切关注点
5. **报告** — 任务总数、每故事任务数、并行机会、MVP 范围建议

**任务格式**（严格）：

```
- [ ] [TaskID] [P?] [Story?] Description with file path
```

| 组件 | 说明 |
|------|------|
| `- [ ]` | Markdown 复选框（必须） |
| `TaskID` | 顺序编号：T001, T002...（必须） |
| `[P]` | 可并行标记（不同文件、无依赖时使用） |
| `[Story]` | 用户故事标签：[US1], [US2]...（仅用户故事阶段） |
| Description | 具体操作 + 精确文件路径（必须） |

**示例**：

```markdown
- [ ] T001 Create project structure per implementation plan
- [ ] T005 [P] Implement authentication middleware in src/middleware/auth.py
- [ ] T012 [P] [US1] Create User model in src/models/user.py
- [ ] T014 [US1] Implement UserService in src/services/user_service.py
```

**任务模板结构**（`tasks-template.md`）：

```markdown
# Tasks: [FEATURE NAME]

## Phase 1: Setup (Shared Infrastructure)
## Phase 2: Foundational (Blocking Prerequisites)
  ⚠️ CRITICAL: No user story work can begin until this phase is complete
## Phase 3: User Story 1 - [Title] (Priority: P1) 🎯 MVP
  ### Tests for User Story 1 (OPTIONAL)
  ### Implementation for User Story 1
## Phase 4: User Story 2 - [Title] (Priority: P2)
  ...
## Phase N: Polish & Cross-Cutting Concerns
## Dependencies & Execution Order
## Parallel Opportunities
## Implementation Strategy
  - MVP First / Incremental Delivery / Parallel Team Strategy
```

**交接命令**：可交接给 `/speckit.analyze` 或 `/speckit.implement`

---

### 3.6 implement — 执行实现

**命令**：`/speckit.implement`

**用途**：按 `tasks.md` 中的任务列表逐阶段执行实现。

**执行流程**：

1. **Setup** — 运行前置脚本，获取 `FEATURE_DIR` 和 `AVAILABLE_DOCS`
2. **检查清单状态** — 扫描 `checklists/` 目录：
   - 统计每个清单的完成/未完成项
   - 若有未完成项：**暂停**并询问是否继续
   - 若全部完成：自动继续
3. **加载实现上下文**：
   - **必需**：`tasks.md`、`plan.md`
   - **可选**：`data-model.md`、`contracts/`、`research.md`、`constitution.md`、`quickstart.md`
4. **项目设置验证** — 检测技术栈并创建/验证 ignore 文件：
   - `.gitignore`、`.dockerignore`、`.eslintignore` 等
   - 按技术栈填充标准模式（Node.js、Python、Java、Go、Rust...）
5. **解析任务结构** — 提取阶段、依赖、并行标记、文件路径
6. **逐阶段执行**：
   - 按阶段顺序完成
   - 尊重依赖：顺序任务按序执行，`[P]` 标记任务可并行
   - 遵循 TDD：测试任务先于对应实现任务
   - 同文件任务必须顺序执行
   - 每阶段完成后验证
7. **执行规则**：
   - Setup 优先 → 测试先于代码 → 核心开发 → 集成 → 打磨验证
   - 完成的任务标记为 `[X]`
   - 失败的非并行任务暂停执行
   - 并行任务失败则报告但继续其他
8. **完成验证** — 所有任务完成、功能匹配规格、测试通过、遵循技术计划

---

### 3.7 analyze — 一致性分析

**命令**：`/speckit.analyze`

**用途**：对 `spec.md`、`plan.md`、`tasks.md` 进行非破坏性跨产物一致性和质量分析。**严格只读**。

**执行流程**：

1. **初始化** — 获取 `FEATURE_DIR`，定位三个核心文件
2. **加载产物** — 渐进式加载最小必要上下文
3. **构建语义模型** — 需求清单、用户故事清单、任务覆盖映射、宪法规则集
4. **检测通行**（最多 50 个发现）：
   - **A. 重复检测** — 近重复需求
   - **B. 歧义检测** — 模糊形容词（"快速"、"可扩展"）、未解决占位符
   - **C. 欠规格** — 缺少对象或可度量结果的需求
   - **D. 宪法对齐** — 违反 MUST 原则
   - **E. 覆盖缺口** — 需求无关联任务、任务无映射需求
   - **F. 不一致** — 术语漂移、实体引用矛盾、排序矛盾、冲突需求
5. **严重度分配**：
   - **CRITICAL**：违反宪法 MUST、缺失核心产物、零覆盖阻塞性需求
   - **HIGH**：重复/冲突需求、模糊安全/性能属性
   - **MEDIUM**：术语漂移、非功能覆盖缺失
   - **LOW**：措辞改进
6. **生成分析报告** — 表格化发现 + 覆盖摘要 + 宪法对齐问题 + 度量
7. **建议下一步** — CRITICAL 则建议修复后再 implement；LOW/MEDIUM 可继续但建议改进
8. **提供修复建议** — 询问是否需要具体修复编辑（**不自动应用**）

---

### 3.8 checklist — 生成质量检查清单

**命令**：`/speckit.checklist <领域描述>`

**用途**：生成"需求的单元测试"——验证需求本身的质量（完整性、清晰性、一致性、可度量性、覆盖率），**不是**验证实现是否正确。

**核心理念**：

| 错误做法（测试实现） | 正确做法（测试需求质量） |
|----------------------|--------------------------|
| "验证按钮点击是否正确" | "是否为所有交互元素定义了键盘导航需求？" |
| "测试错误处理是否工作" | "是否为所有 API 失败模式定义了错误处理需求？" |
| "确认 API 返回 200" | "是否量化了速率限制需求？" |

**执行流程**：

1. **Setup** — 获取 `FEATURE_DIR`
2. **澄清意图** — 最多 3 个上下文问题（范围、风险优先级、深度校准）
3. **加载功能上下文** — `spec.md`、`plan.md`、`tasks.md`
4. **生成检查清单** — 创建 `FEATURE_DIR/checklists/<domain>.md`：
   - **Requirement Completeness** — 所有必要需求是否已文档化？
   - **Requirement Clarity** — 需求是否具体无歧义？
   - **Requirement Consistency** — 需求之间是否对齐无冲突？
   - **Acceptance Criteria Quality** — 成功标准是否可度量？
   - **Scenario Coverage** — 所有流程/情况是否覆盖？
   - **Edge Case Coverage** — 边界条件是否定义？
   - **Non-Functional Requirements** — 性能/安全/可访问性是否规格化？
   - **Dependencies & Assumptions** — 是否文档化并验证？
   - **Ambiguities & Conflicts** — 需要澄清什么？
5. **报告** — 文件路径、项目数、创建/追加状态

**清单项目格式**：

```markdown
- [ ] CHK001 - Are the exact number and layout of featured episodes specified? [Completeness, Spec §FR-001]
- [ ] CHK002 - Is 'prominent display' quantified with specific sizing/positioning? [Clarity, Spec §FR-004]
- [ ] CHK003 - Are hover state requirements consistent across all interactive elements? [Consistency]
```

**常见清单类型**：`ux.md`、`api.md`、`security.md`、`performance.md`

---

### 3.9 taskstoissues — 任务转 GitHub Issues

**命令**：`/speckit.taskstoissues`

**用途**：将 `tasks.md` 中的任务转换为 GitHub Issues（使用 GitHub MCP Server）。

**执行流程**：

1. 运行前置脚本获取任务列表
2. 获取 Git 远程 URL（`git config --get remote.origin.url`）
3. **仅当远程是 GitHub URL 时继续**
4. 为每个任务创建 GitHub Issue
5. **绝不**在非匹配远程的仓库创建 Issue

---

## 4. 集成管理

### 命令总览

```bash
specify integration list                    # 列出可用集成及安装状态
specify integration list --catalog          # 浏览完整目录（内置 + 社区）
specify integration install <key>           # 安装集成
specify integration install <key> --force   # 强制多安装（非安全集成）
specify integration install <key> --script sh   # 指定脚本类型
specify integration install <key> --integration-options="--skills"
specify integration uninstall <key>         # 卸载集成（安全保留已修改文件）
specify integration uninstall <key> --force # 强制卸载（删除已修改文件）
specify integration use <key>              # 设置默认集成（不卸载其他）
specify integration switch <key>           # 切换到不同集成
specify integration upgrade <key>          # 升级集成（差异感知文件处理）
specify integration search <query>         # 搜索集成目录
specify integration info <key>             # 查看集成目录详情
specify integration catalog                # 管理集成目录源
```

### 安装选项

| 选项 | 说明 |
|------|------|
| `--script <type>` | 脚本类型：`sh` 或 `ps` |
| `--force` | 允许多安装（非安全集成） |
| `--integration-options <opts>` | 传递给集成的选项 |

### 卸载安全机制

- 每个安装的文件都有 SHA-256 哈希记录
- 卸载时只删除哈希未变的文件（已修改文件保留）
- `--force` 可强制删除已修改文件

---

## 5. 扩展管理

扩展为 Spec Kit **添加新命令**。

```bash
specify extension list                     # 列出已安装扩展
specify extension list --available         # 列出目录中可用扩展
specify extension list --all               # 已安装 + 可用
specify extension add <name>               # 安装扩展
specify extension add <name> --dev         # 从本地目录安装（开发模式）
specify extension add <name> --from <url>  # 从自定义 URL 安装
specify extension add <name> --priority 5  # 设置解析优先级（数字越小优先级越高）
specify extension remove <name>            # 卸载扩展
specify extension remove <name> --keep-config  # 保留配置文件
specify extension remove <name> --force    # 跳过确认
specify extension search <query>           # 搜索可用扩展
specify extension search --tag <tag>       # 按标签过滤
specify extension search --author <author> # 按作者过滤
specify extension search --verified        # 仅显示已验证扩展
specify extension info <name>              # 查看扩展详情
specify extension update <name>            # 更新扩展到最新版本
specify extension enable <name>            # 启用已禁用的扩展
specify extension disable <name>           # 禁用扩展（不删除）
specify extension set-priority <name> <n>  # 设置解析优先级
specify extension catalog                  # 管理扩展目录
```

### 内置扩展

- **git** — 功能分支工作流（自动分支创建和编号）

---

## 6. 预设管理

预设**定制现有工作流**而不添加新命令。通过模板策略（replace/prepend/append/wrap）覆盖核心模板。

```bash
specify preset list                        # 列出已安装预设
specify preset add <id>                    # 安装预设
specify preset add <id> --from <url>       # 从 URL 安装
specify preset add <id> --dev <path>       # 从本地目录安装
specify preset add <id> --priority 5       # 设置优先级
specify preset remove <id>                 # 移除预设
specify preset search <query>              # 搜索预设目录
specify preset resolve <name>              # 查看哪个模板会被解析
specify preset info <id>                   # 查看预设详情
specify preset set-priority <id> <n>       # 设置优先级
specify preset enable <id>                 # 启用预设
specify preset disable <id>                # 禁用预设
specify preset catalog                     # 管理预设目录
```

### 内置预设

- **lean** — 最小化核心工作流（精简版 SDD）

### 模板解析顺序（4 层）

```
1. 项目本地覆盖    → .specify/templates/overrides/
2. 已安装预设      → .specify/presets/templates/
3. 扩展            → .specify/extensions/templates/
4. 核心            → .specify/templates/
```

### 模板策略

| 策略 | 说明 | 适用范围 |
|------|------|----------|
| `replace` | 完全替换原模板 | 模板 + 命令 + 脚本 |
| `prepend` | 在原模板前插入内容 | 模板 + 命令 |
| `append` | 在原模板后追加内容 | 模板 + 命令 |
| `wrap` | 包裹原模板（使用 `{CORE_TEMPLATE}` 占位符） | 模板 + 命令 + 脚本 |

---

## 7. 工作流引擎

工作流引擎支持多步骤、可恢复的自动化编排。

### 命令

```bash
specify workflow run <source>              # 运行工作流（ID 或 YAML 路径）
specify workflow run <source> -i key=value # 传入输入参数
specify workflow resume <run_id>           # 恢复暂停/失败的工作流
specify workflow status [run_id]           # 查看运行状态
specify workflow list                      # 列出已安装工作流
specify workflow add <source>              # 安装工作流
specify workflow remove <id>               # 卸载工作流
specify workflow search <query>            # 搜索工作流目录
specify workflow info <id>                 # 查看工作流详情和步骤图
specify workflow catalog                   # 管理工作流目录
```

### 内置工作流：Full SDD Cycle

```yaml
# workflows/speckit/workflow.yml
steps:
  - specify          # 创建规格
  - review-spec      # 人工审批关卡（gate）
  - plan             # 生成计划
  - review-plan      # 人工审批关卡（gate）
  - tasks            # 生成任务
  - implement        # 执行实现
```

**运行示例**：

```bash
specify workflow run speckit -i spec="实时聊天系统" -i integration=claude
```

### 10 种步骤类型

| 步骤 | 类型键 | 用途 |
|------|--------|------|
| CommandStep | `command` | 派遣 Spec Kit 命令到集成 CLI |
| ShellStep | `shell` | 运行 Shell 命令 |
| PromptStep | `prompt` | 提示用户输入 |
| GateStep | `gate` | 人工审批关卡（批准/拒绝/中止） |
| IfThenStep | `if` | 条件分支 |
| SwitchStep | `switch` | 多路分支 |
| WhileStep | `while` | While 循环（含 max_iterations） |
| DoWhileStep | `do-while` | Do-While 循环 |
| FanOutStep | `fan-out` | 并行扇出 |
| FanInStep | `fan-in` | 聚合扇出结果 |

### 表达式引擎

支持安全的 Jinja2 子集：点路径访问、比较运算、布尔逻辑、`in`/`not in`、管道过滤器（`default`、`join`、`map`、`contains`）、列表索引、`{{ ... }}` 模板语法。

---

## 8. CLI 自管理

```bash
specify self check       # 检查是否有新版本可用（只读）
specify self upgrade     # 自升级（保留命令面，此版本未实现）
specify version          # 显示版本和系统信息
specify check            # 检查所有必需工具是否安装
```

---

## 9. 项目目录结构

### 初始化后的项目结构

```
my-project/
├── .specify/                        # Spec Kit 配置目录
│   ├── init-options.json            # 初始化选项（脚本类型、集成等）
│   ├── integration.json             # 已安装集成状态
│   ├── feature.json                 # 当前功能目录路径
│   ├── memory/
│   │   └── constitution.md          # 项目宪法
│   ├── templates/
│   │   ├── spec-template.md         # 规格模板
│   │   ├── plan-template.md         # 计划模板
│   │   ├── tasks-template.md        # 任务模板
│   │   ├── constitution-template.md # 宪法模板
│   │   ├── checklist-template.md    # 检查清单模板
│   │   ├── commands/                # 命令模板（9 个）
│   │   │   ├── specify.md
│   │   │   ├── plan.md
│   │   │   ├── tasks.md
│   │   │   ├── implement.md
│   │   │   ├── analyze.md
│   │   │   ├── clarify.md
│   │   │   ├── constitution.md
│   │   │   ├── checklist.md
│   │   │   └── taskstoissues.md
│   │   └── overrides/              # 项目本地模板覆盖
│   ├── scripts/
│   │   ├── bash/                   # Bash 脚本
│   │   └── powershell/             # PowerShell 脚本
│   ├── integrations/               # 集成安装清单
│   ├── extensions/                 # 扩展注册和文件
│   ├── presets/                    # 预设注册和文件
│   └── workflows/                  # 工作流运行状态
├── specs/                           # 功能规格目录
│   └── 001-first-feature/
│       ├── spec.md                  # 功能规格
│       ├── plan.md                  # 实现计划
│       ├── research.md              # 技术研究
│       ├── data-model.md            # 数据模型
│       ├── quickstart.md            # 快速验证指南
│       ├── contracts/               # 接口合约
│       ├── tasks.md                 # 任务列表
│       └── checklists/              # 质量检查清单
│           ├── requirements.md
│           ├── ux.md
│           └── security.md
├── .claude/                         # Claude 集成（示例）
│   └── skills/                      # Skills 命令文件
├── CLAUDE.md                        # Claude 上下文文件
└── ...                              # 项目源码
```

---

## 10. 模板体系

### 页面模板（5 个）

| 模板 | 文件 | 用途 |
|------|------|------|
| 规格模板 | `spec-template.md` | 功能规格结构（用户故事、需求、成功标准） |
| 计划模板 | `plan-template.md` | 实现计划结构（技术上下文、宪法检查、项目结构） |
| 任务模板 | `tasks-template.md` | 任务列表结构（阶段、依赖、并行、实现策略） |
| 宪法模板 | `constitution-template.md` | 项目宪法结构（原则、约束、治理） |
| 检查清单模板 | `checklist-template.md` | 质量检查清单结构 |

### 命令模板（9 个）

| 命令 | 文件 | 用途 | 交接目标 |
|------|------|------|----------|
| `specify` | `specify.md` | 创建功能规格 | → clarify / plan |
| `plan` | `plan.md` | 生成实现计划 | → tasks / checklist |
| `tasks` | `tasks.md` | 生成任务列表 | → analyze / implement |
| `implement` | `implement.md` | 执行实现 | — |
| `constitution` | `constitution.md` | 建立/更新宪法 | → specify |
| `clarify` | `clarify.md` | 澄清规格模糊点 | → plan |
| `analyze` | `analyze.md` | 一致性分析 | — |
| `checklist` | `checklist.md` | 生成质量检查清单 | — |
| `taskstoissues` | `taskstoissues.md` | 任务转 GitHub Issues | — |

### 模板处理管线（8 步）

```
1. 提取 scripts.<type>    → 从 YAML frontmatter 提取脚本
2. 替换 {SCRIPT}          → 注入提取的脚本命令
3. 剥离 scripts 段        → 从 frontmatter 移除 scripts:
4. 替换参数占位符          → {ARGS} / $ARGUMENTS → 代理特定占位符
5. 替换 __AGENT__         → 代理名称
6. 替换 __CONTEXT_FILE__  → 上下文文件路径
7. 重写路径               → scripts/ → .specify/scripts/ 等
8. 替换命令引用            → __SPECKIT_COMMAND_<NAME>__ → 斜杠命令调用
```

---

## 11. 扩展钩子系统

每个命令在执行前后都会检查 `.specify/extensions.yml` 中的钩子。

### 钩子点

| 钩子键 | 触发时机 |
|--------|----------|
| `hooks.before_constitution` | 宪法更新前 |
| `hooks.after_constitution` | 宪法更新后 |
| `hooks.before_specify` | 规格创建前 |
| `hooks.after_specify` | 规格创建后 |
| `hooks.before_clarify` | 澄清前 |
| `hooks.after_clarify` | 澄清后 |
| `hooks.before_plan` | 计划生成前 |
| `hooks.after_plan` | 计划生成后 |
| `hooks.before_tasks` | 任务生成前 |
| `hooks.after_tasks` | 任务生成后 |
| `hooks.before_implement` | 实现前 |
| `hooks.after_implement` | 实现后 |
| `hooks.before_analyze` | 分析前 |
| `hooks.after_analyze` | 分析后 |
| `hooks.before_checklist` | 检查清单生成前 |
| `hooks.after_checklist` | 检查清单生成后 |
| `hooks.before_taskstoissues` | 任务转 Issue 前 |
| `hooks.after_taskstoissues` | 任务转 Issue 后 |

### 钩子类型

- **可选钩子**（`optional: true`）：提示用户可执行，但不自动运行
- **强制钩子**（`optional: false`）：自动执行并等待结果

### 钩子配置示例

```yaml
# .specify/extensions.yml
hooks:
  before_specify:
    - extension: git
      command: speckit.git.create-branch
      description: Create feature branch
      optional: false
  after_implement:
    - extension: ci
      command: speckit.ci.run-checks
      description: Run CI checks
      optional: true
      prompt: "Run CI validation checks"
```

---

## 12. 完整实战示例

### 场景：构建实时聊天功能

```bash
# ═══════════════════════════════════════
# Step 0: 初始化项目
# ═══════════════════════════════════════
specify init chat-app --integration claude
cd chat-app

# ═══════════════════════════════════════
# Step 1: 建立项目宪法
# ═══════════════════════════════════════
/speckit.constitution
# → 定义原则：Test-First、API-First、Observability 等
# → 生成 .specify/memory/constitution.md

# ═══════════════════════════════════════
# Step 2: 创建功能规格
# ═══════════════════════════════════════
/speckit.specify 实时聊天系统，支持消息历史、用户在线状态、消息已读回执
# → 自动创建分支 001-chat-system
# → 生成 specs/001-chat-system/spec.md
# → 生成 specs/001-chat-system/checklists/requirements.md
# → 如有 [NEEDS CLARIFICATION]，交互式澄清

# ═══════════════════════════════════════
# Step 3: （可选）澄清规格
# ═══════════════════════════════════════
/speckit.clarify
# → 最多 5 个针对性问题
# → 答案回写 spec.md

# ═══════════════════════════════════════
# Step 4: 生成实现计划
# ═══════════════════════════════════════
/speckit.plan WebSocket 实现实时消息，PostgreSQL 存历史，Redis 管在线状态
# → Phase 0: 生成 research.md（技术选型研究）
# → Phase 1: 生成 data-model.md、contracts/、quickstart.md
# → 宪法检查通过

# ═══════════════════════════════════════
# Step 5: 生成任务列表
# ═══════════════════════════════════════
/speckit.tasks
# → 生成 specs/001-chat-system/tasks.md
# → 按 User Story 组织：US1(消息发送) → US2(在线状态) → US3(已读回执)
# → 标记并行机会 [P]

# ═══════════════════════════════════════
# Step 6: （推荐）一致性分析
# ═══════════════════════════════════════
/speckit.analyze
# → 检查 spec/plan/tasks 跨产物一致性
# → 报告 CRITICAL/HIGH/MEDIUM/LOW 问题
# → 建议修复（不自动应用）

# ═══════════════════════════════════════
# Step 7: （可选）生成质量检查清单
# ═══════════════════════════════════════
/speckit.checklist UX 和安全性
# → 生成 specs/001-chat-system/checklists/ux.md
# → 生成 specs/001-chat-system/checklists/security.md

# ═══════════════════════════════════════
# Step 8: 执行实现
# ═══════════════════════════════════════
/speckit.implement
# → 检查清单状态 → 逐阶段执行任务 → 标记完成 [X]

# ═══════════════════════════════════════
# Step 9: （可选）任务转 GitHub Issues
# ═══════════════════════════════════════
/speckit.taskstoissues
# → 为每个任务创建 GitHub Issue
```

### 使用工作流引擎一键执行

```bash
# 运行完整 SDD 周期（含人工审批关卡）
specify workflow run speckit \
  -i spec="实时聊天系统，支持消息历史和用户在线状态" \
  -i integration=claude

# 工作流步骤：
# specify → [gate: review-spec] → plan → [gate: review-plan] → tasks → implement
```

### 使用预设和扩展

```bash
# 初始化时安装预设
specify init my-project --integration claude --preset lean

# 后续添加扩展
specify extension add git
specify extension search testing          # 搜索测试相关扩展

# 添加预设
specify preset add healthcare-compliance
specify preset resolve spec-template      # 查看哪个模板会被使用

# 查看模板解析结果
specify preset list
```

### 多集成协作

```bash
# 安装多个集成
specify integration install claude
specify integration install copilot --force   # Copilot 和 Claude 可共存

# 切换默认集成
specify integration use copilot

# 升级集成
specify integration upgrade claude
```

---

## 附录：命令速查表

| 命令 | 用途 | 前置条件 |
|------|------|----------|
| `specify init` | 初始化项目 | 无 |
| `specify check` | 检查工具安装 | 无 |
| `specify version` | 版本信息 | 无 |
| `specify self check` | 检查 CLI 更新 | 无 |
| `/speckit.constitution` | 建立/更新宪法 | 已初始化项目 |
| `/speckit.specify <desc>` | 创建功能规格 | 宪法（推荐） |
| `/speckit.clarify` | 澄清规格 | spec.md 存在 |
| `/speckit.plan [ctx]` | 生成实现计划 | spec.md 存在 |
| `/speckit.tasks` | 生成任务列表 | plan.md 存在 |
| `/speckit.implement` | 执行实现 | tasks.md 存在 |
| `/speckit.analyze` | 一致性分析 | spec + plan + tasks 存在 |
| `/speckit.checklist <domain>` | 生成检查清单 | spec.md 存在 |
| `/speckit.taskstoissues` | 任务转 Issues | tasks.md + GitHub remote |
| `specify integration *` | 管理集成 | 已初始化项目 |
| `specify extension *` | 管理扩展 | 已初始化项目 |
| `specify preset *` | 管理预设 | 已初始化项目 |
| `specify workflow *` | 管理工作流 | 已初始化项目 |
