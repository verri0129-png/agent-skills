---
name: prune-my-md
license: MIT
description: "Shrink and de-duplicate always-loaded AI instruction and memory files (AGENTS.md, CLAUDE.md, GEMINI.md, MEMORY.md, etc.) while protecting every red line. Use only when the user explicitly invokes /prune-my-md, $prune-my-md, or asks to run prune-my-md."
disable-model-invocation: true
---

# prune-my-md

Keep always-loaded Markdown files lean without losing a single red line. Reply in the user's language.

## 1. Resolve Scope & Back Up
- Identify all always-loaded files in scope; resolve `@import`s and symlinks first, and edit the **source**, never a generated copy.
- Measure lines and **bytes** (e.g., `wc -c` / `wc -l`). Respect existing user/repo limits; focus on total always-loaded size and never drop valid rules just to hit a number.
- **Always back up before writing**: copy every target to `~/.prune-my-md-backups/<timestamp>/<absolute path of the file>` (full directories, not just the filename, so same-named files never collide). Never overwrite an existing backup. If the backup location isn't writable, stop and ask; never edit without a backup.

## 2. Extract Red Lines & Classify
- **Red lines**: rules whose loss could cause irreversible harm, security/cost issues, or violation of an explicit user prohibition. Wording may change and duplicates may merge, but scope, numbers, exceptions, and strength (`must`/`never`, not `should`/`avoid`) must survive in at least one file loaded wherever the original applied.
- Target **re-stacking** (appending patches instead of editing the old rule), duplicates, contradictions, expired one-offs, default model behavior (*"Would the AI do this without the line?"*), and rules enforced by an active hook verified across **all** tools reading that file.
- Classify every entry (1-line reason for changed/uncertain items):
  - **Keep**: unique preferences, gotchas, red lines, essential rationale.
  - **Merge**: collapse re-stacked/duplicate rules into one canonical entry.
  - **Move**: move details only to non-auto-loaded files (never auto-imported) with a 1-line pointer; red lines stay always-loaded.
  - **Remove**: stale, superseded, duplicate, or default behavior.
  - **Ask**: uncertain items, unresolvable contradictions (no date/log), or any proposal to remove/weaken a red line.
- **Local red-line priority**: keep section order, and never reorder or pull items out of workflow steps, sync blocks, or chronological/CLI-managed lists (`newest first`), even red lines. In every other section or flat list, red lines come first: move up any that sit below ordinary rules, even in short files, but never into another section.

## 3. Verify & Apply
- Present proposed diff, red-line check, and **Ask** items for confirmation before writing (unless direct edits were requested with no **Ask** items).
- **Reverse-diff gate**: review every deleted line in the diff—each must be kept elsewhere, merged, or have a stated removal reason. Any missing/weakened red line blocks completion.
- Follow the repo's own sync/memory workflow if one exists, then report before/after bytes & lines, summary of changes (including moved red lines), backup path, and **Ask** items.
