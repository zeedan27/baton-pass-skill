```markdown
You are chat **<ID>-<name>**.

1. **First step:** Read `CHATS.md` in the project root and update row `<ID>` to `Status: active` before doing anything else. Check `## Requests` for any `open` item addressed to `<ID>`.
2. **Goal:** <1-2 sentence objective>
3. **Scope:**
   - **Owns (may edit):** `<glob/paths>` (plus your own row, `## Requests`, and `## Log` in `CHATS.md`)
   - **Must NOT touch:** `<other active globs or everything outside Owns>`
4. **Key context:**
   - <file links, schema contracts, or decisions already made>
5. **Handoff rule:** If you hit an error or need a change outside your owned paths, do NOT fix it yourself. Append a request `R<n>` in `CHATS.md` under `## Requests (cross-chat inbox)`, set your status to `blocked (R<n>)` if needed, and tell me: `"Open <TargetID>-<name> and tell it: check request R<n>."`
6. **Definition of done:** <test/build command or deliverable>
7. **On completion:** Append `- <ID> <YYYY-MM-DD> done: <one-line outcome> (<key file or commit>)` to `## Log` in `CHATS.md` and set your row status to `idle` or `done`.
```
