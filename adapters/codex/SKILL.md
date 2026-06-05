# DUPAS Delivery Protocol — Codex / QoderWork Adapter

> This adapter uses the full skill format with frontmatter, references directory, and automatic triggering.
> Install the `.skill` package directly in QoderWork, or use this directory structure with Codex.
>
> 此适配器使用完整 skill 格式，包含 frontmatter、references 目录和自动触发机制。
> 在 QoderWork 中直接安装 `.skill` 包，或在 Codex 中使用此目录结构。

---

## Structure / 结构

This adapter directly uses the root `SKILL.md` as its core file. No duplication needed.
此适配器直接使用根目录的 `SKILL.md` 作为核心文件，无需重复。

```
codex/
└── SKILL.md    ← symlink or copy from root SKILL.md
                  链接或复制自根目录 SKILL.md
```

The `references/templates.md` template library is loaded from the repo root.
`references/templates.md` 模板库从仓库根目录加载。

---

## Platform-Specific: Trigger Conditions / 平台特定：触发条件

The SKILL.md frontmatter `description` field handles automatic triggering on QoderWork/Codex:
SKILL.md 的 frontmatter `description` 字段在 QoderWork/Codex 上处理自动触发：

```yaml
description: DUPAS Delivery 是一个交付增强 Skill。它会先匹配模板，再调用专业 Skill 执行，最后按验收标准检查和修复，让普通 AI 输出变成可直接使用的交付物。普通的随手润色、随手代码片段、日常问答不触发；当用户要求可提交、可发布、可汇报、可交付的版本时触发。
```

---

## Platform-Specific: Tool Mapping / 平台特定：工具映射

The "Specialist Skill Dispatch" section in SKILL.md maps to QoderWork/Codex skill names:
SKILL.md 中的"专业 Skill 调度"部分映射到 QoderWork/Codex 的技能名称：

| Generic Role / 通用角色 | QoderWork Skill Name / 技能名 |
|--------------------------|-------------------------------|
| Document / DOCX | `docx` |
| Presentation / PPT | `pptx` |
| PDF operations | `pdf` |
| Spreadsheet | `xlsx` |
| Layout / Portfolio | `kami` |
| Frontend / UI | (use built-in code tools) |
| Code workflow | (use built-in code tools) |

---

## Notes / 备注

This is the "native" adapter — the SKILL.md was originally designed for this platform format. Other adapters (Claude, Cursor, generic) are derived from this version.
这是"原生"适配器——SKILL.md 最初就是为该平台格式设计的。其他适配器（Claude、Cursor、通用）均派生自此版本。
