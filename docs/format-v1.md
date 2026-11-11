# `CHATS.md` Format Specification (v1)

`CHATS.md` is a pull-based coordination registry located in the project root. External tools and skills (such as `SCOPE`) rely on this v1 layout as a stable contract.

## Version Header

Line 1 of `CHATS.md` **must** be the HTML comment:

```markdown
<!-- format: v1 -->
```

## Required Sections

### 1. `## Active chats`

Tracks active, blocked, or idle chat lanes.

```markdown
## Active chats
| ID | Name | Status | Owns (paths) | Current task |
|---|---|---|---|---|
| C01 | planner | active | docs/**, task_plan.md | Spec + splitting |
| C02 | auth-api | active | src/auth/** | JWT refresh |
| C03 | ui-forms | blocked (R1) | src/ui/forms/** | waiting on R1 |
```

- **`ID`**: `C01`, `C02`, … Zero-padded to at least 2 digits. Monotonically increasing; **never reused** even after archiving.
- **`Name`**: Short `kebab-case` role or module name. Refer to a chat in prose and prompts as `<ID>-<Name>` (e.g., `C02-auth-api`).
- **`Status`**: One of `active` | `blocked` (optionally `blocked (R<n>)`) | `idle` | `done`.
- **`Owns (paths)`**: Comma-separated file paths or globs this chat is permitted to modify. Active chats must have disjoint path sets.
- **`Current task`**: Short phrase describing the immediate work item.

### 2. `## Requests (cross-chat inbox)`

Routes bugs, contract mismatches, or blockers across chat boundaries without polluting context.

```markdown
## Requests (cross-chat inbox)
| # | From -> To | Issue | Status |
|---|---|---|---|
| R1 | C03 -> C02 | POST /auth/login returns 500 on empty body (src/auth/login.ts) | open |
```

- **`#`**: `R1`, `R2`, … Monotonically increasing; **never reused**.
- **`From -> To`**: `<SenderID> -> <ReceiverID>` using ASCII arrow `->`.
- **`Issue`**: Concise 1-line description including the file, endpoint, or error symptom.
- **`Status`**: `open` | `in-progress` | `resolved (<one-line resolution summary>)`.

### 3. `## Log (append-only)`

Chronological audit trail of completed tasks and major notes.

```markdown
## Log (append-only)
- C02 2026-11-12 done: refresh-token rotation (src/auth/token.ts)
- C01 2026-11-12 note: assigned C02 and C03 lanes (CHATS.md)
```

- Format: `- <ID> <YYYY-MM-DD> <done|note>: <one-line outcome> (<key file or commit>)`

---

## Concurrency & Hygiene Rules

1. **Row Ownership & Shared Registry:** `CHATS.md` is shared by all chats, so do not list `CHATS.md` inside a single chat's exclusive `Owns (paths)`. A chat may only edit its own row in `## Active chats` (exception: `C01-planner` may create rows when spawning lanes, and any chat may archive `done` rows).
2. **Append-Only Mutation:** New requests and log entries are always appended at the bottom of their sections. Resolving a request modifies **only** its `Status` cell.
3. **Path Disjointness:** Two `active` chats must not own overlapping paths. If shared edits are unavoidable, `C01-planner` arbitrates or assigns separate git worktrees/branches.
4. **80-Line Ceiling:** Keep `CHATS.md` under ~80 lines so reading it costs minimal tokens. Move `done` chats, `resolved` requests, and older log lines to `CHATS.archive.md`.
