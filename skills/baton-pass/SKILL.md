---
name: baton-pass
description: Coordinates parallel AI coding chats using a shared CHATS.md registry, path ownership lanes, cross-chat error requests, and paste-ready handoff briefs. Use when a task spans multiple independent modules, when an error appears outside the current chat's scope, when a chat becomes long or noisy, when a fresh-eyes review is needed, or when the user asks about parallel chats or agents.
---

# baton-pass

Coordinate parallel manual AI chats without file collisions or context bloat.

## 1. Triggers: When to Split vs. Stay

| Split into a new chat when... | Do NOT split when... |
|---|---|
| Work touches independent modules or disjoint file paths | Work is tightly coupled or edits the same files |
| Task type shifts (research vs. build vs. debug vs. review) | Steps are strictly sequential (step B needs step A's output) |
| An error occurs outside this chat's `Owns (paths)` | Total task is small (~5 steps or fewer) |
| Topic switched, or chat has heavy logs / test dumps | Active chats would exceed 4 (warn user first) |
| A fresh-eyes code review or verification is needed | |

**Strategy (Hybrid, Gradual by Default):**
Start with a single chat (`C01-planner`) to write the spec and identify independent lanes. Spawn additional chats only when lanes are genuinely independent or a split trigger fires. Cap active chats at **3–4**; warn the user before exceeding 4. Never pre-create idle chats.

---

## 2. Procedures

### Procedure A: First Run (Initialize Registry)
When `CHATS.md` does not exist and a split trigger fires or multi-chat work begins:
1. Create `CHATS.md` in the project root from `templates/CHATS.template.md` (must start with `<!-- format: v1 -->`).
2. Register this chat as `C01` (`planner` or current domain name) with status `active`, owned paths, and current task.
3. Append an initialization line to `## Log`.

### Procedure B: Joining as an Existing or New Chat
At the start of a task when `CHATS.md` exists:
1. Read `CHATS.md`.
2. Find your assigned `ID` + `Name` row (or add your row if newly spawned) and set `Status` to `active`.
3. Check `## Requests (cross-chat inbox)` for any row where `To` matches your ID and `Status` is `open`.
4. Address open requests addressed to you before starting new feature work, unless the user instructs otherwise.

### Procedure C: Suggesting a Split & Writing the Brief
When a split trigger fires:
1. Tell the user in 1–3 lines why splitting saves tokens or avoids collisions.
2. Assign the next unused `C<NN>` ID (zero-padded, never reused) and a `kebab-case` name.
3. Verify the proposed `Owns (paths)` does not overlap with any `active` or `blocked` chat in `CHATS.md`.
4. Add or reserve the row in `CHATS.md` (status `idle` until opened) and output a paste-ready brief using `templates/CHAT-BRIEF.template.md`.

### Procedure D: Cross-Chat Handoff (Out-of-Scope Error)
When you encounter a bug, failing test, or needed change outside your `Owns (paths)`:
1. **Do NOT fix or edit files outside your owned paths.**
2. Look up which chat owns that path in `CHATS.md` (or propose a new chat if unowned).
3. Append a new row `R<n>` (never reuse IDs) to `## Requests (cross-chat inbox)` with `From -> To`, a 1-line `Issue` (file/endpoint + symptom), and `Status: open`.
4. If blocked by this issue, change your own row's `Status` to `blocked (R<n>)`.
5. Tell the user: `Open <ID>-<name> and tell it: check request R<n>.`

### Procedure E: Finishing a Task & Archiving
When a task or request is completed:
1. If you resolved a Request `R<n>`, update its `Status` cell to `resolved (<1-line fix summary>)` and tell the user: `Open <FromID>-<name> and tell it: R<n> is resolved, continue.`
2. Append one line to `## Log`: `- <ID> <YYYY-MM-DD> done: <one-line outcome> (<key file or commit>)`.
3. Update your row's `Status` to `idle` (if awaiting more work in this lane) or `done` (if lane is complete).
4. **Keep `CHATS.md` under ~80 lines:** Move `done` chat rows, `resolved` requests, and old log entries to `CHATS.archive.md` (creating it if needed).

---

## 3. Hard Rules

1. **Shared Registry Exception:** Every chat may edit `CHATS.md` (and `CHATS.archive.md`), but ONLY its own row in `## Active chats`, plus appending/resolving items in `## Requests` and appending to `## Log`.
2. **Zero Path Overlap:** Two `active` chats must never own overlapping code/doc globs in `Owns (paths)`. If overlap is unavoidable, ask `C01-planner` to re-slice or use separate git branches/worktrees (`git worktree add`).
3. **Never Self-Fix Foreign Modules:** Always route cross-module fixes via `R<n>` requests.
4. **Line Budget:** Keep live `CHATS.md` <= 80 lines by archiving finished items to `CHATS.archive.md`.
