---
trigger: always_on
description: Coordinates parallel chats via CHATS.md when present or when a task should split across chats.
---

# baton-pass Rule

1. ** Dormant on small tasks:** Only activate if `CHATS.md` exists in the project root OR a split trigger fires (independent modules, task-type shift, out-of-scope error, noisy/long context, or fresh-eyes review).
2. **When `CHATS.md` exists:**
   - **Start of task:** Read `CHATS.md`, register or update your `C<NN>` row (`Status: active`), and check `## Requests` for `open` items addressed to you.
   - **Out-of-scope error:** Never edit files outside your `Owns (paths)`. Append `R<n>` to `## Requests` and tell the user: `Open <ID>-<name> and tell it: check request R<n>.`
   - **End of task:** Update your row status (`idle`/`done`), resolve any handled request, and append a 1-line entry to `## Log`. Archive finished rows to `CHATS.archive.md` if `CHATS.md` exceeds 80 lines.
3. **When a split trigger fires:** Briefly suggest splitting (1–3 lines) and offer a paste-ready brief using the `baton-pass` skill.
