# DUPAS Delivery

**AI generates. DUPAS delivers.**

让 AI 不止会回答，还能交付成品。自动匹配模板、调用专业能力、检查并修复输出——你拿到的是能直接提交、汇报、发布的成品，不是还要改一轮的草稿。

---

## Why

```
  没有 DUPAS                              有 DUPAS
  ─────────                               ─────────
  "帮我写个项目方案"                        "帮我写个项目方案"
       ↓                                       ↓
  AI 生成看起来还行的内容                  匹配方案模板 → 调用专业 Skill
       ↓                                  → 按验收标准检查 → 修复问题
  缺章节、数据是编的、                            ↓
  没有风险分析、格式不对                  结构完整、数据有来源、
       ↓                                  风险已分析、格式规范
  复制到另一个 AI 改结构                          ↓
       ↓                                  可直接提交的成品
  还有"待定""TODO"没填
       ↓
  再来一轮……
       ↓
  改 3-4 轮终于能用
```

---

## What You Get

**少返工** — 内置 13 种文档骨架和 10 套验收标准。AI 不再从零猜结构，而是按经过验证的模板填充，按标准检查。

**像成品** — 普通 AI 输出像草稿。DUPAS 的目标是交付物：结构完整、数据有来源、格式规范、无遗漏。

**自动搭配专业能力** — 你不需要知道该用哪个 Skill。DUPAS 自动扫描环境中可用的专业能力（文档、PPT、PDF、数据分析等），在需要的时候调用，最后统一验收。

**稳定感** — 不是随便聊聊。有流程、有模板、有检查、有修复。每次输出的质量下限是稳定的。

---

## Covers

| 类别 | 支持的交付物 |
|------|-------------|
| 商业 | 项目方案、Pitch Deck、PRD |
| 分析 | 竞品分析、市场调研、数据分析报告、行业报告 |
| 技术 | 技术架构方案、白皮书、AI 产品白皮书、代码审查报告 |
| 运营 | 周报、项目复盘 |
| 内容 | 文章、博客 |

模板库会自己长大：你可以喂入自己的模板或任何 GitHub 开源模板库，AI 也会在使用中发现并建议收纳新模板。

---

## Install

大多数 Agent 平台支持直接从 GitHub 安装 Skill。将本仓库地址添加到你的平台即可。

手动安装：

```bash
# QoderWork / Codex：下载 dupas-delivery.skill 直接安装
# 通用：复制 adapters/generic/prompt.md 到你的 AI 系统提示
```

更多平台和适配方式见 [adapters/](adapters/)。

---

## How It Works

```
你的任务 → 匹配模板 → 调度专业 Skill → 执行 → 验收 → 修复 → 交付成品
```

DUPAS 是编排者，不是执行者。它不替代专业 Skill，而是在它们之上做流程、模板和验收。没有对应专业 Skill 时，AI 按模板直接完成。

---

## Repo

```
├── SKILL.md                 # 核心流程（唯一真相来源）
├── references/
│   └── templates.md         # 模板库（13 骨架 + 10 验收清单）
└── adapters/                # 平台适配（手动安装时用）
    ├── generic/prompt.md    # 任何 AI 复制即用
    ├── claude/CLAUDE.md
    ├── cursor/rules.md
    └── codex/SKILL.md
```

---

## Contribute

- **新模板** — 提交 PR 到 `references/templates.md`
- **新平台适配器** — 见 [adapters/README.md](adapters/README.md)
- **翻译** — 将内容翻译为其他语言
- **Bug** — 开 issue

---

## License

Code & templates: [MIT](LICENSE) — free to use, modify, and distribute.

**DUPAS** and **DUPAS Delivery** are brand names reserved by the project author. You may use, fork, and build upon the code, but you may not use the DUPAS name to represent your fork or derivative product as official DUPAS software.
