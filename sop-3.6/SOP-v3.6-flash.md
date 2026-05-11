# SOP v3.6‑flash：AI Coding 下的“1 大 2 小”跨仓优化快速流

> 适用场景：已有系统上的中等强度跨仓优化与功能演进（例如接口演进、前后端联动改版、重要路径体验优化），但项目整体架构已存在，不是从 0 搭建。强调 **在有限时间内完成可靠变更并留存价值信息**。

---

## 0. 核心哲学与适用边界

### 0.1 核心哲学

- 用 **小工作区（各自 repo 内的 OpenSpec）** 维护代码级事实（What），保证行为规格与代码原子绑定。
- 用 **大工作区（workspace‑root/coordination）** 沉淀跨仓 intent、API 契约与经验决策（Why & How），避免每次需求从零口述。
- 对已有系统做优化时，优先复用既有架构与约束，而不是把每次需求当成”重写一遍系统”。
- **Flash 仅使用 OpenSpec**（不使用 SpecKit），因为 Flash 面向已有系统的迭代，基础规格已存在，无需重新建立宪法与澄清。

### 0.2 适用与不适用

适用：

- 前后端都需要改，但底层服务架构和部署体系基本稳定。
- 接口字段增加、状态机扩展、校验逻辑增强、关键交互与性能优化。
- 需要跨仓协作，但团队目标是在“几天级别”完成变更，而不是几周级别的大改造。

不适用（改用 3.6‑pro）：

- 全新的产品线或服务，从 0 搭建。  
- 涉及基础设施重构、微服务拆分、领域边界重划。  
- 需要从无到有设计系统级架构、数据模型与环境矩阵。

---

## 1. 工作区结构与角色

### 1.1 物理结构（沿用 v3.5）

```text
workspace-root/                   # 大工作区（统筹区，Claude 驻场）
  coordination/
    changes/                      # 跨仓变更协调单：intent + API 契约
    architecture-decisions/       # ADR：重要架构决策与代价记录
    training-assets/              # 经验资产：联调坑、业务样例、AI 提示等
    repo-map.md                   # （可选）多仓结构与职责说明
    domain-glossary.md            # （可选）业务术语与状态词典

  frontend-repo/                  # 小工作区 A：前端代码仓（Codex 驻场）
    .git/
    openspec/
      project.md
      specs/                      # 前端当前行为的 source of truth
      changes/                    # 前端拟议变更（tasks + delta specs）

  backend-repo/                   # 小工作区 B：后端代码仓（Codex 驻场）
    .git/
    openspec/
      project.md
      specs/                      # 后端当前行为的 source of truth
      changes/                    # 后端拟议变更（tasks + delta specs）
```

### 1.2 角色映射

| 角色 | 所在工作区 | 主要工具 | 核心职责 |
| --- | --- | --- | --- |
| Owner | 大工作区 | Claude Code | 定义目标、边界、验收标准；主导协调单与例外。 |
| Builder（前端） | 前端小工作区 | Codex / 其它 Code Agent | 按 tasks 实现前端代码与测试。 |
| Builder（后端） | 后端小工作区 | Codex / 其它 Code Agent | 按 tasks 实现后端代码与测试。 |
| Reviewer | 小工作区 / 大工作区 | 任意 Agent | 进行 Intent / Code / Spec Review（按等级选择）。 |
| Spec Agent | 前/后端小工作区 | 任意 Agent | 执行 verify / sync / archive，维护各自 living specs。 |

> 基本隔离规则：  
> - 小工作区 specs **只写行为事实**，不写业务故事。  
> - 大工作区 coordination **只写 intent / 契约 / 决策 / 经验**，不写具体代码实现细节。

---

## 2. 变更分级与 3.6‑flash 使用条件

沿用 v3.3/3.5 的分级，只调整“是否强制进入 3.6‑flash 流程”。

### 2.1 判定流程

1. 是否线上故障或阻断性生产问题？⇒ **Hotfix**。  
2. 是否涉及安全、权限、数据迁移、兼容性、跨模块状态流转？⇒ **L 级**。  
3. 是否涉及跨仓接口或跨仓数据语义？⇒ **默认 L 级**。  
4. 是否仅为文案 / 日志 / 小样式且无行为变化？⇒ **S 级**。  
5. 其余 ⇒ **M 级**。

### 2.2 哪些走 3.6‑flash

| 等级 | 是否建议使用 3.6‑flash | 说明 |
| --- | --- | --- |
| S | 否 | 直接改代码，提交说明写清影响面即可。 |
| M（单仓） | 可选 | 可只在小工作区内走最小 OpenSpec 流程，不必动大工作区。 |
| M（跨仓） | 建议 | 使用精简版协调单与 API 契约，但不做重度架构设计。 |
| L | 必须 | 使用完整的 3.6‑flash 跨仓流（但不升级为 3.6‑pro 级别新项目流程）。 |
| Hotfix | 视影响面 | 先修后补账；后续补协调单与经验沉淀可参考 3.6‑flash 模式。 |

---

## 3. 标准工作流：3.6‑flash 跨仓优化

### 3.1 阶段一：大工作区拆解与派发（轻量版）

**执行者**：Owner + Claude Code

目标：在已有系统基础上，补上这次变更的 **intent / 边界 / API 契约**，而不是重新写一份完整 PRD。

1. 在 `workspace-root/` 唤醒 Claude，输入原始需求，明确：
   - 这次为什么做（业务动机）；
   - 已有哪些相关行为和接口；
   - 哪些明确不做（Non-goals）。
2. Claude 阅读 `frontend-repo/` 与 `backend-repo/` 的 `project.md` 和部分 specs，识别影响域。
3. Claude 在 `coordination/changes/<change-name>.md` 写一份**精简协调单**：
   - Meta：Owner、Level、Status；
   - Proposal：问题、目标、非目标、验收；
   - API Interface Contract：只写本次变更涉及的接口与字段；
   - Frontend / Backend Boundary：谁负责什么、不负责什么；
   - Progress 勾选项（轻量版）。
4. Owner 只改“边界与验收”，确认不改变既有系统的架构假设。
5. Owner 要求 Claude 生成 **前后端初始化命令**，用于在小工作区建立 change + handoff。

> 与 3.6‑pro 区分：此处 **不要求**在 coordination 层补完整的 system overview / environment matrix，只在已有架构框架内对本次变更加一层清晰的 intent 与契约。

### 3.2 阶段二：小工作区并发实现

**执行者**：Codex 前端 / Codex 后端

步骤：

1. 在前/后端仓库执行初始化命令：
   - `openspec new <change-name>`；
   - 写入 `openspec/changes/<change-name>/handoff.md`（由大工作区生成）。
2. 各自运行 **Baseline Refresh**：

   ```bash
   openspec list --json
   openspec status --change "<change-name>" --json
   ```

   用来确认：
   - 是否已有相关 change 正在进行或已归档；
   - 当前 specs 是否与本次协调单假设一致。

3. Codex 在各自仓库内：
   - 读取 `handoff.md` 与 coordination 契约；
   - 生成本仓 `proposal.md`（只写本仓职责下的 What）；
   - 拆出 `tasks.md`（控制单个 task 在 30–90 分钟内可完成、触达文件不超过 3–5 个）；
   - 编写本仓 `delta spec`（只描述本仓行为变化）。
4. 使用 `openspec apply` 或等效流程按 task 实现代码，并补测试。

### 3.3 阶段三：小工作区验证与归档

1. 每个小工作区自行运行测试，确保变更符合 `delta spec`。
2. 执行：
   - `openspec verify` / `/opsx-verify`；
   - `/opsx-sync`；
   - `/opsx-archive`。
3. 执行 `git commit -m "<change-name>"`。  
   要求 specs 与代码改动在同一 commit 内完成。

### 3.4 阶段四：大工作区复盘与经验沉淀

**执行者**：Owner + Claude Code

1. 在大工作区让 Claude 审视前后端对应 change 的最后一次 commit（使用 `git log -p` 或等效方式）。
2. 仅提炼：
   - 是否存在临时妥协（例如接口设计为兼容旧前端而复杂化等）；
   - 是否踩到值得记录的坑（例如某配置在测试环境与生产环境表现不一致）。
3. 根据需要更新：
   - `coordination/architecture-decisions/ADR-xxxx.md`；
   - `coordination/training-assets/lessons.md`；
   - 升级 `coordination/domain-glossary.md`（如引入新术语或状态）。
4. 将协调单 `Status` 标记为 `Closed`，并记录结果摘要。

---

## 4. Builder Agent / Reviewer / Spec Agent 行为规则（Flash 版）

### 4.1 Builder Agent 必须 / 不得

必须：

- 按 `handoff.md` 的指引，仅在本仓范围内实现变更，不越权设计对端职责。  
- 每次编码前做 Baseline Refresh，避免基于过期 specs 作决定。  
- 按 `tasks.md` 逐项推进，完成后勾选并简要记录验证方式。  
- 对任何行为变化补足相应测试，无法测试时明确说明原因。  
- 遇到发现 coordination 契约不可实现的情况时 **立即暂停**，在协调单中写明原因，等待 Owner 在大工作区调整契约。

不得：

- 跳过 tasks 直接大面积重构代码。  
- 在小工作区自行修改跨仓契约（例如随意变更返回结构）。  
- 在实现会话中擅自执行 archive。  
- 用主观总结替代测试结果或运行日志。

### 4.2 Reviewer 与 Spec Agent（Flash 版）

- M 级跨仓：至少由 Owner 或指定 Reviewer 对 coordination 与两侧 `proposal/tasks/delta spec` 做一次 Intent / Spec 一致性检查。  
- L 级跨仓：
  - 必须进行 Intent Review、Code Review 与 Spec Consistency Review（可由 AI+人协作完成）；
  - Spec Agent 独立会话执行 verify/sync/archive，并让 Owner 过目 living spec diff。

---

## 5. 完成定义（Done of 3.6‑flash）

### 5.1 L 级跨仓变更

- coordination/changes/<change-name>.md：Status=Closed，边界与契约保持自洽；
- 前端、后端各自 change 已 verify/sync/archive，`openspec/specs` 准确反映当前事实；
- 前后端代码均已通过必要测试并 `git commit`；
- 若存在架构层影响，ADR 已补充；
- 若存在高价值经验，lessons 中已记录。

### 5.2 M 级跨仓变更

- coordination/changes/<change-name>.md：记录本次 intent、边界与契约（可精简）；
- 参与仓库的 change 已完成 verify/sync/archive；
- 至少一次 Intent / Spec 一致性检查通过；
- 若该变更产生可复用经验，training-assets 中有相应条目。

### 5.3 M 级单仓变更

- 在对应仓库建立 change，完成最小 `proposal/tasks/delta spec`；
- Baseline Refresh 已执行；
- 变更已验证并 verify/sync/archive；
- 视情况在大工作区 training-assets 中补经验（可选）。

