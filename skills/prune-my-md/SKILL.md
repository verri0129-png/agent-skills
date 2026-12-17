---
name: prune-my-md
license: MIT
description: "Audit and prune always-loaded AI files (AGENTS.md, CLAUDE.md, GEMINI.md, MEMORY.md, etc.) without losing or weakening your rules. Use only when the user explicitly invokes /prune-my-md, $prune-my-md, or asks to run prune-my-md."
disable-model-invocation: true
---

# prune-my-md

Never invent rules. Reply in the user's language.

## 1. Back Up
- Find all always-loaded files in scope. Resolve `@import`s and symlinks; edit only the source.
- Copy each file to `~/.prune-my-md-backups/<timestamp>/before/<absolute path>`. Never overwrite a backup. If this fails, stop and ask.

## 2. Find
- **Patch pile-up**: one rule that keeps collecting exceptions, dates, or notes, or several rules patching one topic.
- **Duplicates**: the same rule repeated in one file or across files.
- **Expired**: its stated end date has passed, or a later rule explicitly replaced it. Looking old, or naming something missing on this computer, is not proof.
- **Generic advice**: lines like "write clean code" with no number, path, tool, preference, or prohibition of the user's.
- **Already enforced**: a setting or script blocks it. Open any the rule names; don't guess.
- **Contradictions**: two rules that can't both be followed in the same situation. Check each rule against all the others.
- **Regrowth**: compare with the latest `after/` backup or Git history. Report growth in bytes and removed rules that came back. If neither exists, say so.

## 3. Propose
- **Rewrite** pile-ups and same-file duplicates as one shorter rule stating what is true now. Cut repeated wording, extra examples, and history that no rule requires. Splitting lines is not a rewrite.
- **Remove** expired rules, generic advice, and only the already enforced part of a rule.
- **Move** detail needed for only one kind of task to an existing folder no tool auto-loads (e.g. `docs/`, not `.claude/rules/` or `.cursor/rules/`). Leave one line: "Before <task>, read <path>." If none exists, ask.
- **Contradictions**: if one is a special case, merge them as rule plus exception. If dates, Git history, or the user's words show which is newer, propose the newer. Otherwise ask. Current code is not evidence.
- **Ask** about cross-file duplicates, and rules whose meaning or validity is unclear. Group the questions; for each, quote the rules, say what the AI would do differently, and recommend one choice. Leave those rules unchanged until answered.

Keep the order, every number, every valid exception, and each rule's strength (`must` stays `must`).

If a clear rule keeps being broken, keep it and suggest a setting or script; don't build it.

Show a ```diff block now, with reasons and bytes saved.

## 4. Confirm and Apply
- Write only after the user approves.
- Every deleted line must be kept elsewhere, merged, or have a stated reason.
- Save the result under the same backup's `after/`. Report bytes before/after and the backup path. Follow the repo's sync workflow if it has one.
