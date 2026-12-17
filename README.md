**English** | [繁體中文](./README.zh-TW.md)

# Agent Skills

Open-source **Agent Skills** (`SKILL.md`) for AI tools and agents that support the `SKILL.md` standard or load Markdown instruction and memory files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `MEMORY.md`, etc.).

| Skill | What it does |
|---|---|
| [`prune-my-md`](./skills/prune-my-md/SKILL.md) | Audits and prunes always-loaded AI instruction and memory files: finds duplicates, expired or generic rules, contradictions, and parts already enforced by scripts; backs up first, shows a `diff`, and writes only after you approve, without reordering or weakening your rules. |

---

## Why `prune-my-md`

Instruction and memory files grow over time. AI assistants often append new notes at the end instead of editing existing lines, leaving duplicates, outdated rules, and contradictions.

`prune-my-md` cleans up these files with a conservative four-step workflow (back up, find, propose, confirm and apply):
- **Checks seven concrete issues:** Finds patch pile-ups (one rule collecting exceptions, dates, or notes, or several rules patching one topic), same-file and cross-file duplicates, expired rules (stated end date passed or explicitly replaced), generic advice with no user-specific number, path, tool, preference, or prohibition, parts already enforced by a setting or script (it opens named files instead of guessing), contradictions across rules, and byte regrowth against the latest `after/` backup or Git history.
- **Proposes safe cuts and grouped questions:** Rewrites pile-ups and same-file duplicates into one shorter rule stating what is true now (splitting lines does not count as a rewrite). Removes expired rules, generic advice, and only the part already enforced by a setting or script. Moves task-specific detail to an existing plain folder that no AI tool auto-loads (for example `docs/`, asking you where if none exists, and avoiding auto-loaded rule folders such as `.claude/rules/` or `.cursor/rules/`) with a one-line pointer. Groups cross-file duplicates and unclear rules into questions with quotes, behavioral differences, and a recommended choice, leaving them untouched until answered.
- **Preserves order and rule strength:** Keeps existing section and item order (never hoists or reorders lines), and keeps every number, valid exception, and rule strength (`must` stays `must`). Shows a ```` ```diff ```` block on the first pass with reasons and bytes saved. Every deleted line must be kept elsewhere, merged, or have a stated reason.
- **Before/after backups and explicit approval:** Resolves `@import`s and symlinks so only source files are edited. Copies each file to `~/.prune-my-md-backups/<timestamp>/before/<absolute path>` without overwriting old backups, writes only after you approve, saves the updated file under `after/`, and reports bytes before/after and the backup path.

> **Note:** Always review the proposed `diff` block yourself before approving changes.

### Working alongside built-in tools
Built-in diagnostics and context tools (such as `/doctor` or `/compact` in Claude Code) work well alongside `prune-my-md`. This skill focuses on auditing the instruction and memory files themselves: opening named scripts and settings to verify enforcement, tracking regrowth across `before/` and `after/` snapshots, keeping your original rule order and strength intact, and waiting for your approval before writing.

## Quick start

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

- **Compatibility & testing:** Works with the `SKILL.md`-compatible tools above (v1 tested across Claude Code, Antigravity / Gemini CLI, Codex, OpenCode, and Qwen Code; v2 redesign verified with blind runs on Claude Code).

### Example (illustrative before / after)

```markdown
<!-- Before (6 rules: duplicate indentation rules, generic advice, expired temporary rule, prohibition at the end) -->
- Use spaces, not tabs.
- Write clean, maintainable code.
- Always run tests before commit.
- Note: Use 2 spaces for indentation in TS files.
- Temporary (until 2025-12-31): skip lint check on Friday deploy.
- NEVER force-push to main or delete production data.

<!-- After (3 rules: duplicates merged, generic and expired rules removed; original order and final prohibition kept in place) -->
- Use spaces, not tabs; use 2 spaces in TS files.
- Always run tests before commit.
- NEVER force-push to main or delete production data.
```

## Changelog

### v2.0.0 (2026-12-17)
- **Removed rule reordering:** Dropped red-line classification and local red-line hoisting; existing section and item order is now always preserved.
- **Removed subjective default-behavior cuts:** Replaced "Would the AI do this without the line?" with a concrete check that only removes generic advice lacking user-specific numbers, paths, tools, preferences, or prohibitions.
- **Four-step workflow with mandatory diff and approval:** Standardized on Back Up, Find, Propose, and Confirm and Apply; always prints a ```` ```diff ```` block with reasons and bytes saved on the first turn and waits for approval before writing.
- **Before/after backups and regrowth tracking:** Backups now use `~/.prune-my-md-backups/<timestamp>/before/<absolute path>` plus an `after/` snapshot, and compare against the latest `after/` backup or Git history to report byte growth and removed rules that came back.
- **Stricter evidence for removal and moving:** Expired rules require a passed end date or explicit replacement; script/setting enforcement requires opening the named file and removes only the enforced part; moving task-specific details targets plain folders like `docs/` (or asks if none exists) and avoids auto-loaded rule folders across tools (such as `.claude/rules/` or `.cursor/rules/`).
- **Contradictions and cross-file duplicates:** Merges special cases as rule plus exception, proposes newer rules only when backed by dates/Git/user words, and groups unclear items or cross-file duplicates into questions with quotes, behavioral impact, and a recommendation.

### v1.0.0 (2026-12-17)
- Initial release with red-line protection, local red-line priority, timestamped backups, and `Keep / Merge / Move / Remove / Ask` classification.

## Contributing

Feel free to fork this repository, adapt it to your workflow, or open an issue or PR if you have improvements to share.

## License

[MIT](./LICENSE)
