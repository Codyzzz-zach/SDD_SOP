# SOP v3.5：AI Coding 下的"1 大 2 小"多工作区协同流程

> 基于 v3.4 热更新，补回两项关键防护机制：Baseline Refresh 与 Builder Agent 行为规则。

---

## 0. 工作区与角色总览

### 0.1 物理结构

```text
workspace-root/                   <-- 大工作区（统筹区，Claude 驻场）
  coordination/
    changes/                      <-- 跨仓变更协调单：intent + API 契约
    architecture-decisions/       <-- ADR：架构决策与代价记录
    training-assets/              <-- 经验资产：联调坑、业务样例、AI 提示等

  frontend-repo/                  <-- 小工作区 A：前端代码仓（Codex 驻场）
    .git/
    openspec/
      project.md
      specs/                      <-- 前端当前行为的 source of truth
      changes/                    <-- 前端拟议变更（tasks + delta specs）

  backend-repo/                   <-- 小工作区 B：后端代码仓（Codex 驻场）
    .git/
    openspec/
      project.md
      specs/                      <-- 后端当前行为的 source of truth
      changes/                    <-- 后端拟议变更（tasks + delta specs）

  workspace-root.code-workspace   <-- VS Code / Cursor / Claude Code 工程入口
```

### 0.2 角色与窗口

| 角色 | 所在工作区 | 主要使用工具 | 职责 |
|---|---|---|---|
| Owner | 大工作区 | Claude Code | 定义目标、边界、验收标准，主导协调单与 ADR。 |
| Builder (前端) | 前端小工作区 | Codex / 其它 Code Agent | 按 tasks 实现前端代码与测试。 |
| Builder (后端) | 后端小工作区 | Codex / 其它 Code Agent | 按 tasks 实现后端代码与测试。 |
| Reviewer | 两侧小工作区 / 大工作区 | 任意 Agent | 做 Intent / Code / Spec Review（根据等级选择）。 |
| Spec Agent | 前/后端小工作区 | 任意 Agent | 执行 verify/sync/archive，维护各自 living specs。 |

> 最重要的隔离：**小工作区的 specs 只描述代码级行为事实；大工作区的 coordination 只描述业务 intent、API 契约和架构决策。两者通过文件引用连接，不互相复制。**

---

## 1. 变更分级

变更分级沿用 v3.3/v3.4 的判定规则，只调整"在哪一层产物"上体现强度。

### 1.1 判定规则

1. 线上故障或阻断性生产问题 ⇒ **Hotfix**。
2. 涉及安全、权限、数据迁移、兼容性、跨模块状态流转 ⇒ **L 级**。
3. 涉及跨仓接口、跨仓数据语义或联调路径 ⇒ **L 级**。
4. 纯文案、日志、小样式且无行为变化 ⇒ **S 级**。
5. 其余默认 **M 级**。

### 1.2 不同等级的"多工作区策略"

| 等级 | 是否用到大工作区 | 是否需要跨仓协调单 | 小工作区 OpenSpec 强度 |
|---|---|---|---|
| S | 否，可不动大工作区 | 否 | 可不建 change，直接改代码 + 说明影响面。 |
| M | 可选，仅单仓时可不动 | 否（单仓） | 建立 change，最小 `proposal/tasks/delta spec`。 |
| L | 必须 | 必须 | 前后端建立同名 change，并引用 coordination 契约。 |
| Hotfix | 完成后必须复盘 | 视影响面决定 | 小工作区先修再补最小 change + 回写 specs。 |

---

## 2. 标准目录规范

### 2.1 coordination/changes/ 协调单

`coordination/changes/<change-name>.md` 是整个流程的"总领工单"，用于串联多工作区：

推荐字段：

```md
# Change: <change-name>

## 0. Meta
- Owner: <name>
- Level: S / M / L / Hotfix
- Status: Draft / In Progress / Closed
- Linked Frontend Change: frontend-repo/openspec/changes/<change-name>/
- Linked Backend Change: backend-repo/openspec/changes/<change-name>/

## 1. Proposal (Why)
- 背景：
- 问题：
- 目标：
- 非目标：
- 业务验收标准：

## 2. API Interface Contract (What over the wire)

```yaml
endpoints:
  - name: getUserProfile
    method: GET
    path: /api/v1/users/{id}
    request:
      params:
        - name: id
          type: string
    response:
      200:
        body:
          type: UserProfile
      404:
        body:
          type: Error
    auth: required
    notes:
      - "后端需保证 200 响应延迟 < 200ms P95"
      - "前端需在 404 时展示空态文案而非报错弹窗"
```

## 3. Frontend / Backend Boundary
- 前端负责：
- 后端负责：
- 兼容性约束：
- 回滚策略：

## 4. Progress (只写事实，不写情绪)
- [ ] Backend contract ready
- [ ] Frontend tasks ready
- [ ] Integration test passed
- [ ] Frontend archived
- [ ] Backend archived
- [ ] Change closed
```

> 注意：这份协调单 **只存在于大工作区**，小工作区不得复制粘贴其中的业务背景，只通过链接来引用其中的 API 契约与边界描述。

### 2.2 architecture-decisions/ ADR

当某次变更引入架构层面对未来有影响的决策时，在此记录 ADR：

```md
# ADR-0001: 用户资料改为通过 Profile Service 聚合

- Date: 2026-05-09
- Status: Accepted
- Context:
  - 当前用户资料分散在 A、B、C 三个服务中，前端需要多次调用。
- Decision:
  - 引入 Profile Service 作为聚合层，对外暴露统一 API。
- Consequences:
  - 优点：前端代码简化，联调次数减少。
  - 代价：Profile Service 成为额外的运维点；链路更长，需监控。
- Related Changes:
  - coordination/changes/feature-user-profile.md
```

### 2.3 training-assets/

用于沉淀"给下一次 AI / 人类看一眼就能绕坑"的内容：

- 常见联调坑点
- 典型业务场景 walkthrough
- 一些高价值的 prompt 模板（例如如何描述这套系统给新 AI）

---

## 3. L 级跨仓变更：端到端工作流

以下是你日常最难的场景，也是本 SOP 的主战场：前后端都要改、且要一起上线。

### 3.1 阶段一：大工作区拆解与派发

**执行者**：Owner + Claude Code

1. 在 `workspace-root/` 唤醒 Claude，输入原始需求。
2. Claude 读取 `frontend-repo`、`backend-repo` 的代码与 OpenSpec specs，分析影响面。
3. Claude 在 `coordination/changes/<change-name>.md` 中生成：
   - Proposal：Why + 验收
   - API Interface Contract：强结构化的 YAML/JSON 契约
   - 前后端边界：分别负责什么，不负责什么
4. Owner 读一遍，只改"边界"和"验收"，不在此阶段纠结实现细节。
5. Owner 要求 Claude 生成 **前后端初始化命令**，供手动粘贴到各自小工作区终端执行。

示例（后端）：

```bash
cd backend-repo
openspec new feature-user-profile
cat << 'EOF' > openspec/changes/feature-user-profile/handoff.md
# 执行指引（后端）

请读取上游契约：
- ../../coordination/changes/feature-user-profile.md 中的【API Interface Contract】与【Backend responsible】

要求：
- 不要重新发明接口，只能在发现契约不可实现时，提出修改建议并暂停执行。
- 请基于契约拆解后端 tasks.md 和 delta specs，然后开始编码和测试。
EOF
```

前端类似，只是 `Frontend responsible` 部分不同。

> 核心：大工作区只派发"契约 + 执行指引"，不直接控制小工作区的实现细节；小工作区只吃契约，不重新抄袭业务文档。

### 3.2 阶段二：小工作区并发实现

**执行者**：Codex 前端 / Codex 后端

#### 3.2.1 Baseline Refresh（编码前必做）

在每个小工作区开始编码之前，必须刷新当前事实：

```bash
openspec list --json
openspec status --change "<change>" --json
```

检查：

- 是否有其他 change 已 archive。
- living specs 是否变化。
- 当前 proposal/design 是否仍成立。
- tasks 是否需要重拆。

> **为什么必须**：防止 AI 从过时的上下文出发，导致实现与当前系统事实不一致。

#### 3.2.2 按指引执行

在各自仓库内：

1. 运行上一步的初始化命令，建立 `openspec/changes/<change-name>/` 和 `handoff.md`。
2. 让 Codex 打开 `handoff.md`，根据指引：
   - 读取 coordination/changes 的契约
   - 生成本仓的 `proposal.md`（可以非常短：只写与本仓相关的 What）
   - 拆分 `tasks.md`：每个 task 控制在 30–90 分钟可完成、涉及文件不超过 3–5 个
   - 编写本仓的 `delta spec`：只描述代码行为变化（HTTP 请求如何处理、状态如何变化等）
3. 使用 `openspec apply <change>` 或等效流程按 task 实现代码，并补相应测试。

#### 3.2.3 Builder Agent 行为规则

Builder Agent **必须**：

- 使用 `openspec apply <change>` 或等价流程。
- 读取 OpenSpec CLI 返回的 contextFiles（自动生成的上下文包）。
- 按 tasks 逐项实现。
- 每完成一项更新 `tasks.md` checkbox。
- 行为变化同步补测试，或说明无法测试原因。
- 遇到设计不成立、任务不清、范围扩大时暂停。

Builder Agent **不得**：

- 跳过 tasks 直接改代码。
- 把顺手重构混入当前 change。
- 自己执行 archive（archive 由 Spec Agent 在独立会话执行）。
- 用自己的总结替代验证结果。
- 发现契约不可实现时擅自漂移——必须暂停并回大工作区修改契约。

> **暂停规则**：当 Codex 发现 API 契约与现实实现无法兼容时，**必须写明原因并停下**，提示 Owner 回到大工作区修改 coordination 契约，而不是在小工作区擅自漂移契约。

### 3.3 阶段三：小工作区验证与归档

**执行者**：Codex + Spec Agent 视角

1. 小工作区运行测试，确保本仓代码行为符合 `delta spec`。
2. 执行 `openspec verify` 检查 change 一致性。
3. 执行 `openspec sync` 和 `openspec archive`，将 `delta spec` 合并入本仓 `openspec/specs/`。
4. 执行 `git commit`，保证 Specs 与代码在同一 commit 内。

> 归档时写的是"现在系统是什么"，不是"这次改了什么"。这一点延续 v3.3 的原则。

### 3.4 阶段四：大工作区复盘与知识沉淀

**执行者**：Owner + Claude Code

回到 `workspace-root/`：

1. 让 Claude 调用 `git log -p` 或等效命令，审视前后端对本 change 的最后一次提交。
2. 对 Claude 下达清晰指令：
   - 不要复述所有 diff
   - 只回答：
     - 是否有偏离原契约的临时妥协？
     - 有哪些坑点值得沉淀为经验？
3. Claude 根据指令更新：
   - 如有架构层决策，写入 `architecture-decisions/ADR-xxxx.md`
   - 如有联调坑点，写入 `training-assets/lessons.md` 或分 change 的经验文件
4. 在 `coordination/changes/<change-name>.md` 中更新状态为 `Closed`，并记录最终结果摘要。

---

## 4. M 级、本地单仓变更的简化路径

对于只涉及前端或者只涉及后端的 M 级变更，可采用更轻的流程：

1. **可跳过大工作区**：由 Owner 直接在对应小工作区里建立 change，写一个最小 `proposal.md`（包含 Why / What / Non-goals / Acceptance）。
2. **Baseline Refresh**：编码前执行 `openspec list` + `openspec status`，确认当前事实。
3. 照常拆 `tasks.md` 与 `delta spec`，实现、测试、verify/sync/archive。
4. 若该变更对全局架构或跨仓行为无影响，则大工作区仅在阶段四统一复盘时酌情更新 training-assets 即可，无需 coordination/changes 记录。

> 这样保证：L 级和重要变更严格经过大工作区统筹；大量日常 M 级变更不被强行拉高流程复杂度。

---

## 5. Hotfix 流程在"1 大 2 小"架构下的处理

Hotfix 仍保持"先救火，后补账"的原则，但补账分为"小工作区补事实"和"大工作区补经验"两层：

1. 故障发生时，在出问题的小工作区直接定位和修复，确保服务恢复。
2. 修复后立即补：
   - 至少一条回归测试（单测/集成/MCP）
   - 一个最小 `proposal.md` 与 `tasks.md`
   - 必要的 `delta spec`（描述行为从错误状态变成正确状态）
3. 执行 verify/sync/archive，提交代码。
4. 回到大工作区，由 Claude 协助写 Hotfix 复盘：
   - 记录故障症状、根因链路、修复方式
   - 将"如何避免再次发生"写入 `training-assets/`
   - 如涉及架构层问题，补 ADR

---

## 6. 常见失败模式与防御动作

| 失败模式 | 典型症状 | 防御动作 |
|---|---|---|
| 聊天工程 | 需求只存在于对话，不落地到 coordination 或 change | L/M/Hotfix 必须先建 coordination/changes 或仓内 change。 |
| 小工作区越权设计 | Codex 在前端/后端重写大段业务 Proposal | handoff.md 明确禁止，发现就回到大工作区调整 coordination。 |
| 契约漂移 | 后端改了响应体但没更新 coordination 契约 | 小工作区一旦发现无法实现契约必须暂停，让大工作区更新契约。 |
| Specs 臃肿 | `openspec/specs` 里充斥业务叙事 | 只允许写行为与约束，故事背景一律移到 coordination/training-assets。 |
| Archive 断层 | 代码合并了，但 specs 没更新 | Spec Agent 独占 archive 步骤，并在完成定义中强制检查。 |
| 多窗口搬运疲劳 | 你频繁在 Claude 与 Codex 之间复制需求 | 用 scripted handoff：统一让 Claude 输出可复制的 shell 命令和文件路径。 |
| 从过期事实出发 | AI 基于 outdated specs 实现 | Baseline Refresh 作为编码前强制步骤。 |
| Agent 越权行为 | Builder 自己 archive 或顺手重构 | Builder Agent 行为规则明确 must/must not。 |

---

## 7. 完成定义

### 7.1 L 级跨仓变更完成

- coordination/changes/<change-name>.md 状态为 Closed，边界与契约最终形态清晰。
- 前端、后端各自的 change 已 verify/sync/archive，`openspec/specs` 反映当前事实。
- 前端、后端代码均已通过必要测试并 `git commit`。
- 若有架构演进，ADR 已记录在 architecture-decisions/ 中。
- 若有重要经验/坑点，已记录在 training-assets/ 中。

### 7.2 M 级单仓变更完成

- 对应小工作区建立了 change 并通过 Intent Review（可由 Owner+Agent 完成）。
- Baseline Refresh 已执行，确认从当前事实出发。
- 实现与测试通过，变更已 verify/sync/archive，Specs 不失真。
- 若该变更对全局经验有价值，大工作区在复盘时已补充 training-assets。

### 7.3 Hotfix 完成

- 故障已恢复，核心路径验证通过。
- 小工作区已补回归测试与最小 OpenSpec change，并完成 archive。
- 大工作区完成故障复盘，记录在 coordination/training-assets 与必要 ADR 中。

---

## 8. v3.5 相比 v3.4 的变化

v3.5 是最小范围热更新，仅补回两项 v3.3 已验证有效但 v3.4 遗漏的防护机制：

| 变化 | 说明 |
|---|---|
| Baseline Refresh | 编码前强制刷新当前事实（`openspec list` + `openspec status`），防止 AI 从过期语境出发。 |
| Builder Agent 行为规则 | 明确 must/must not 约束，在多 Agent 场景下约束更关键而非更不重要。 |
| 新失败模式 | 增补"从过期事实出发"和"Agent 越权行为"两种失败模式。 |

其他 v3.4 新增的有价值优化（handoff、契约模板、ADR、training-assets、契约漂移暂停、Hotfix 双层补账）全部保留。