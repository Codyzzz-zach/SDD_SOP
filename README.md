# AISDD-SOP

AI 辅助软件交付标准操作流程。

## 当前版本

| 版本 | 定位 | 文件 |
|------|------|------|
| **v3.5** | 完整版 SOP（Pro 模式） | [sop-v3.5/](sop-v3.5/) |
| **v3.6** | Flash / Pro 双轨制 | [sop-3.6/](sop-3.6/) |
| **v3.61** | SpecKit 上游建基 + OpenSpec 下游迭代 | [sop-3.61/](sop-3.61/) |

## 文档结构

```
AISDD-SOP/
├── README.md                       # 本文件
├── adoption-guide.md               # 采纳指南
├── role-playbook.md                # 角色手册
├── templates.md                    # 模板库
├── version-evolution-experience.md # 版本演进经验（v2.1→v3.4）
├── sop-v3.5/                       # v3.5 完整版
│   ├── SOP-v3.5.md
│   ├── adoption-guide.md
│   ├── role-playbook.md
│   ├── templates.md
│   ├── training-cases.md
│   └── appendix-mcp.md
├── sop-3.6/                        # v3.6 Flash/Pro 双轨
│   ├── SOP-v3.6-flash.md           # Flash 轨道（仅 OpenSpec）
│   ├── SOP-v3.6-pro.md             # Pro 轨道（SpecKit 建基 + OpenSpec 迭代）
│   └── dual-tool-bridge.md         # 双工具桥接规范
└── sop-3.61/                       # v3.61 双工具复用版
    ├── SOP-v3.61.md                # SpecKit 大文档投影到 OpenSpec 小文档
    └── dual-tool-reuse-bridge.md   # 双工具复用桥
```

## 快速开始

1. **新团队**：先读 [adoption-guide.md](adoption-guide.md)
2. **了解角色**：读 [role-playbook.md](role-playbook.md)
3. **找模板**：查 [templates.md](templates.md)
4. **选版本**：小项目用 v3.6 Flash，跨仓/大项目优先用 v3.61，高风险治理型项目再用 v3.5
