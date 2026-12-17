**English** | [繁體中文](./README.zh-TW.md)

# Agent Skills

Open-source **Agent Skills** (`SKILL.md`) for AI tools and agents that support the `SKILL.md` standard or load Markdown instruction and memory files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `MEMORY.md`, etc.).

| Skill | What it does |
|---|---|
| [`prune-my-md`](./skills/prune-my-md/SKILL.md) | Shrinks always-loaded AI instruction and memory files by removing duplicates, re-stacked rules, and stale entries while protecting every red line. |

---

## Why `prune-my-md`

Instruction and memory files grow over time. AI assistants often append new patches at the end instead of editing old rules, leaving contradictions and bloat that dilute model attention and cause the AI to miss or forget critical constraints.

`prune-my-md` fixes this with subtraction:
- **Anti-restacking & deduplication:** Collapses repeated, patched, or cross-file duplicate rules into a single canonical entry.
- **Red-line protection & reverse-diff check:** Preserves the scope, numbers, exceptions, and strength of every red line across merges, and audits every deleted line in the diff before completion.
- **Local red-line priority:** Moves buried or appended red lines to the top within their section or flat list, while preserving deliberate section order, sync blocks, and chronological/CLI-managed lists.
- **Byte & limit aware (no arbitrary cuts):** Measures total always-loaded bytes and lines, respects existing user/repo limits, and never drops valid rules just to hit a number.
- **AI judgment & timestamped backups:** Resolves imports/symlinks first, classifies entries (`Keep` / `Merge` / `Move` / `Remove` / `Ask`), confirms changes first, and always saves a timestamped backup under `~/.prune-my-md-backups/<timestamp>/` before writing.

### Why build this instead of using built-ins or existing tools?
- **Official built-ins across agents** (e.g., `/doctor` or `/memory` in Claude Code, `/compact` in Antigravity/Codex for chat history, or byte caps like Codex's `project_doc_max_bytes`) only flag bloat, truncate oversized files, or compact chat turns—they don't merge re-stacked patches inside `AGENTS.md`/`CLAUDE.md`/`GEMINI.md`/`MEMORY.md`, hoist buried red lines to the top, or verify that every red line keeps its scope and strength before and after editing.
- **Community tools & optimizers** mostly focus on splitting rules into subfolders, compressing session logs, or running external CLI/benchmark scripts—none matched a zero-dependency single-file workflow with strict red-line protection, so I built this.

## Quick Start

```bash
# Via skills CLI
npx skills add verri0129-png/agent-skills --skill prune-my-md
```

Or copy `skills/prune-my-md/` into your tool's skills folder and invoke it manually:
- **Claude Code:** copy to `~/.claude/skills/prune-my-md/` (or `.claude/skills/prune-my-md/`) and run `/prune-my-md`.
- **Codex:** copy to `~/.agents/skills/prune-my-md/` (or `.agents/skills/prune-my-md/`) and run `$prune-my-md`.
- **OpenCode:** copy to `.agents/skills/prune-my-md/` (or `~/.agents/skills/prune-my-md/`) and run `@prune-my-md`.
- **Qwen Code:** copy to `.qwen/skills/prune-my-md/` (or `~/.qwen/skills/prune-my-md/`) and run `/prune-my-md`.
- **Antigravity / Gemini CLI:** copy to `.agents/skills/prune-my-md/` and ask to run `prune-my-md` in chat.

- **Tested:** Claude Code, Antigravity / Gemini CLI, Codex, OpenCode, Qwen Code.

### Example (Before / After)

```markdown
<!-- Before (5 rules: duplicate rules, buried red line, stale one-off) -->
- Use spaces, not tabs.
- Always run tests before commit.
- Note: Use 2 spaces for indentation in TS files.
- Temporary: skip lint check on Friday deploy.
- NEVER force-push to main or delete production data.

<!-- After (3 rules: red line hoisted, duplicates merged, stale removed) -->
- NEVER force-push to main or delete production data.
- Use spaces, not tabs; use 2 spaces in TS files.
- Always run tests before commit.
```

## Contributing

Feel free to fork it, adapt it to your own workflow, or open an issue or PR if you have a better approach to share.

## License

[MIT](./LICENSE)
