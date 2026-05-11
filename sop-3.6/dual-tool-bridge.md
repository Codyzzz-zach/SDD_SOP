# 双工具桥接规范：SpecKit ↔ OpenSpec

> 版本说明：本文档属于 v3.6 的“SpecKit → OpenSpec 迁移”模型。v3.61 已将推荐模型调整为“SpecKit 大工作区建基 → projections 投影 → 各仓 OpenSpec 落地”。新项目优先参考 `../sop-3.61/dual-tool-reuse-bridge.md`。

## 1. 工具定位对比

| 维度 | SpecKit | OpenSpec |
|------|---------|----------|
| 包名 | `specify-cli` (Python) | `@fission-ai/openspec` (Node.js) |
| 核心单元 | Spec（规格文件） | Change（变更容器） |
| 规格组织 | `.specify/specs/<NNN>-<short-name>/` | `openspec/specs/<capability>/spec.md` |
| 宪法 | `.specify/constitution.md` — 不可违背原则 | 无原生支持，通过 config.yaml rules 投影 |
| 增量修改 | 无（全量覆盖） | Delta Spec（ADDED/MODIFIED/REMOVED/RENAMED） |
| 需求澄清 | `clarify` — 交互式5问消歧 | 无 |
| 跨制品分析 | `analyze` — 自动检测矛盾/遗漏 | `verify` — 三维度验证（实现层面） |
| 需求质量 | `checklist` — 需求的"单元测试" | 无 |
| 归档 | 无 | `archive` — 保留决策历史 |
| 适合阶段 | 0→1 建基 | 1→N 迭代 |

## 2. 场景判定

| 场景 | 推荐工具 | 原因 |
|------|----------|------|
| 新项目从零开始 | SpecKit → OpenSpec | 需要宪法和澄清建立根基 |
| 已有项目做功能迭代 | OpenSpec | 基础规格已存在，Delta Spec 足够 |
| 需要定义"不可违背原则" | SpecKit | constitution 是核心能力 |
| 需求模糊需要消歧 | SpecKit | clarify 交互式澄清 |
| 轻量级 bug 修复或小功能 | OpenSpec | Change 流程快速闭环 |
| 多人协作的大型新项目 | SpecKit → OpenSpec | 建基需要宪法，迭代需要归档 |

## 3. SpecKit → OpenSpec 迁移流程

### 3.1 前置条件

- SpecKit `analyze` 报告零 CRITICAL 问题
- 至少一个功能已实现并通过测试
- 项目 Owner 确认 Foundation 阶段完成

### 3.2 迁移步骤

```
Step 1: 标记 .specify/ 为只读
        → 在 AGENTS.md 中声明 .specify/ Foundation 只读
        → 在 .specify/ 目录添加 .migration-lock 文件

Step 2: 转换规格
        → SpecKit spec → OpenSpec main spec
        → 保留行为需求（WHEN/THEN），剔除实现细节
        → 按 capability 重新组织目录结构

Step 3: 投影宪法
        → constitution MUST → config.yaml rules
        → constitution SHOULD → AGENTS.md 引用段落

Step 4: 初始化 OpenSpec
        → 运行 openspec 初始化
        → 确认 config.yaml schema: spec-driven
        → 确认 main specs 已就位

Step 5: 验证迁移
        → 对比迁移前后规格覆盖率
        → 确认宪法规则在 config.yaml/AGENTS.md 中生效
        → 创建第一个 OpenSpec Change 做试运行
```

### 3.3 规格转换规则

| SpecKit 内容 | OpenSpec 对应 | 处理方式 |
|-------------|--------------|----------|
| 行为需求（WHEN/THEN） | `openspec/specs/<capability>/spec.md` | 直接转换，保留 WHEN/THEN/AND 格式 |
| 数据模型定义 | design.md（在 Change 中） | 不进入 main spec，实现时在 Change 的 design 中定义 |
| 技术选型决策 | config.yaml context | 写入项目上下文 |
| 非功能需求 | `openspec/specs/<capability>/spec.md` | 作为独立 Requirement 保留 |
| 实现细节（代码级） | 不迁移 | 属于实现层，不属于规格层 |

### 3.4 宪法投影示例

SpecKit constitution:
```markdown
## MUST
- 所有 API 端点必须返回标准错误格式
- 用户数据必须加密存储
- 每个功能必须有对应的测试

## SHOULD
- 优先使用 TypeScript 严格模式
- API 版本化从 v1 开始
```

OpenSpec config.yaml 投影:
```yaml
schema: spec-driven

context: |
  API versioning starts from v1
  Prefer TypeScript strict mode

rules:
  proposal:
    - All API endpoints must return standard error format
    - User data must be encrypted at rest
    - Every feature must have corresponding tests
```

AGENTS.md 引用:
```markdown
## SpecKit Foundation Reference

本项目的 Foundation 阶段由 SpecKit 建立，宪法原文见 `.specify/constitution.md`（只读）。
以下规则持续生效：
- 所有 API 端点必须返回标准错误格式
- 用户数据必须加密存储
- 每个功能必须有对应的测试
```

## 4. 回退机制

### 4.1 何时重新激活 SpecKit

| 触发条件 | 动作 |
|----------|------|
| 需要定义全新能力域（不在现有 capability 中） | 重新启动 SpecKit specify + clarify |
| 需要修改宪法（MUST 级规则变更） | 重新启动 SpecKit constitution |
| 基础规格需要重新澄清（需求模糊导致多次返工） | 重新启动 SpecKit clarify |
| analyze 检测到跨制品矛盾 | 重新启动 SpecKit analyze |

### 4.2 回退流程

1. 解除 `.specify/` 只读标记
2. 在 SpecKit 中执行需要的命令（constitution/specify/clarify/analyze）
3. 更新宪法投影（config.yaml rules 和 AGENTS.md）
4. 重新标记 `.specify/` 为只读
5. 在 OpenSpec 中创建 Change 反映新增/修改的规格

## 5. 常见问题

**Q: .specify/ 目录在迁移后可以删除吗？**
A: 不可以。.specify/ 是 Foundation 阶段的历史记录，标记为只读后保留。宪法原文和原始规格始终可查。

**Q: 迁移后 OpenSpec 的 Change 中可以引用 SpecKit 的规格吗？**
A: 可以。在 design.md 中可以引用 `.specify/constitution.md` 或 `.specify/specs/` 中的内容作为决策依据。

**Q: 两个工具的规格格式不同，转换会丢失信息吗？**
A: 行为需求不会丢失（WHEN/THEN 格式通用）。实现细节（数据模型、技术选型）按设计不进入 main spec，它们属于 Change 级别的 design 决策。

**Q: Flash 轨道什么时候需要 SpecKit？**
A: 通常不需要。Flash 面向已有系统迭代，基础规格已存在。只有在迭代中发现基础规格严重缺失时，才考虑局部使用 SpecKit 的 clarify 或 analyze。
