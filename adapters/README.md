# Platform Adapters / 平台适配器

> **Most users don't need this directory.** If your agent platform supports installing skills from GitHub, just install the repo directly.
> **大部分用户不需要这个目录。** 如果你的 Agent 平台支持从 GitHub 安装 Skill，直接安装本仓库即可。

Adapters are thin wrappers for platforms that don't support auto-install from GitHub. They only handle platform-specific trigger conditions and tool mapping.
适配器是给不支持从 GitHub 自动安装的平台的薄封装层，只处理平台特定的触发条件和工具映射。

DUPAS Delivery Protocol 的核心流程在根目录 `SKILL.md` 中维护唯一版本。
The core workflow is maintained as a single source of truth in `SKILL.md` at the repo root.

---

## Adapter Status / 适配状态

| Platform | Adapter | Status | Maintainer |
|----------|---------|--------|------------|
| Generic (any AI) | [`generic/prompt.md`](generic/prompt.md) | ✅ Ready | Core team |
| QoderWork / Codex | [`codex/SKILL.md`](codex/SKILL.md) | ✅ Ready | Core team |
| Claude | [`claude/CLAUDE.md`](claude/CLAUDE.md) | ✅ Ready | Core team |
| Cursor | [`cursor/rules.md`](cursor/rules.md) | ✅ Ready | Core team |
| Dify / Coze | — | 🟡 Planned | Looking for contributors |
| Cherry Studio | — | 🟡 Planned | Looking for contributors |
| Other | — | 🔵 Open | Community welcome |

---

## Adapter Design Principles / 适配器设计原则

1. **Core logic stays in SKILL.md** — adapters never duplicate the workflow, they reference it.
   **核心逻辑留在 SKILL.md** — 适配器不复制流程，只引用它。

2. **Adapters handle three things only:**
   适配器只处理三件事：
   - **Trigger conditions** — when should this skill activate on this platform?
     触发条件 — 什么情况下在该平台上激活？
   - **Tool mapping** — what are the platform-specific tool/skill names?
     工具映射 — 该平台上的工具/技能名称是什么？
   - **Format wrapping** — what file format does this platform expect?
     格式封装 — 该平台期望什么文件格式？

3. **When core SKILL.md changes**, all adapters should be checked for consistency. The adapter file itself should rarely need changes unless trigger conditions or tool names change.
   **当核心 SKILL.md 变更时**，应检查所有适配器的一致性。除非触发条件或工具名变更，适配器文件本身很少需要修改。

---

## Contributing a New Adapter / 贡献新适配器

1. Create a directory under `adapters/` with the platform name
   在 `adapters/` 下以平台名创建目录

2. Create the adapter file in the platform's expected format
   以该平台期望的格式创建适配器文件

3. The adapter file should:
   适配器文件应：
   - Reference `SKILL.md` as the core workflow source
     引用 `SKILL.md` 作为核心流程来源
   - Define platform-specific trigger conditions
     定义平台特定的触发条件
   - Map specialist skills to platform-specific tool names
     将专业 skill 映射为平台特定的工具名

4. Update the status table above
   更新上方状态表

5. Submit a PR
   提交 PR
