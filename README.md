<p align="center">
  <img src="assets/banner.png" alt="baton-pass" width="100%" />
</p>

# baton-pass

Running everything in one marathon AI chat bloats your context window, burns tokens on every turn, and degrades reasoning quality. **`baton-pass`** is a zero-dependency Markdown skill that tells your agent when to split work into a separate chat, generates a paste-ready brief for the new chat, and coordinates parallel chats through a lightweight `CHATS.md` registry. Each chat gets a numbered ID (`C01-planner`, `C02-auth-api`), explicit file-path ownership so edits never collide, and a cross-chat request inbox (`R1`, `R2`) to hand off out-of-scope bugs cleanly.

---

## Install

### Option A: Global Install (Google Antigravity)
Copy the skill and the always-on rule into your global Antigravity config so it works in every workspace:

```powershell
# PowerShell (Windows)
Copy-Item -Recurse skills\baton-pass "$HOME\.gemini\antigravity\skills\baton-pass"
Copy-Item rules\baton-pass.md "$HOME\.gemini\antigravity\rules\baton-pass.md"
```

```bash
# macOS / Linux
cp -r skills/baton-pass ~/.gemini/antigravity/skills/baton-pass
cp rules/baton-pass.md ~/.gemini/antigravity/rules/baton-pass.md
```

### Option B: Per-Project Install (Antigravity / Claude Code / Codex)
Copy into your repository's `.agents/` folder:

```bash
mkdir -p .agents/skills .agents/rules
cp -r skills/baton-pass .agents/skills/baton-pass
cp rules/baton-pass.md .agents/rules/baton-pass.md
```

---

## 2-Minute Quickstart

1. **Start in one chat (`C01-planner`).** Ask your agent to plan your feature as usual.
2. **Let it suggest the split.** When the plan touches independent folders (e.g., `src/auth/**` and `src/ui/**`) or a split trigger fires, the agent creates `CHATS.md` and outputs a paste-ready brief for `C02-auth-api`.
3. **Open a second chat and paste the brief.** `C02-auth-api` reads `CHATS.md`, marks itself `active`, and stays strictly inside `src/auth/**`.
4. **Hand off cross-module bugs via `R<n>`.** If `C03-ui-forms` hits a 500 error in `src/auth/login.ts`, it won't touch `src/auth/`. It logs `R1` (`C03 -> C02`) in `CHATS.md` and tells you:
   > `Open C02-auth-api and tell it: check request R1.`
5. **Finish & archive.** Each chat logs a 1-line summary in `## Log`. Completed rows move to `CHATS.archive.md` so `CHATS.md` stays under ~80 lines.

See [`examples/cross-module-error-demo.md`](examples/cross-module-error-demo.md) for a complete step-by-step trace and [`docs/format-v1.md`](docs/format-v1.md) for the `CHATS.md` v1 specification.

---

## Honest Limits

- **Pull-based (you are the courier):** Separate chat windows cannot push messages to each other directly. Chats synchronize by reading `CHATS.md` at the start of a task and updating it at the end. You paste the initial brief or a 4-word wakeup (`check request R1`).
- **Cannot auto-open windows:** The agent writes the exact prompt to paste; you open the tab.
- **How it saves tokens:** Parallel chats do not make LLM calls free—they save tokens by keeping each chat's context short and focused instead of re-sending a 100k-token history on every turn.
- **File collisions:** Disjoint `Owns (paths)` globs prevent conflicts in one working tree. If two chats must touch shared files, give each chat its own git branch or worktree (`git worktree add`).

---

## `baton-pass` vs. Antigravity `swarm`

| Feature | `baton-pass` (this skill) | Antigravity Built-in `swarm` |
|---|---|---|
| **Control** | Manual tabs you supervise directly | Autonomous background workers on a shared board |
| **Token / Quota Cost** | Low — idle chats cost zero; no coordinator/narrator overhead | Quota-heavy — coordinator, workers, monitor & narrator all spend turns |
| **Best for** | Daily 2–4 chat workflows, incremental splits, debugging handoffs | Large 5–10+ slice refactors where you want hands-off execution |

---

## Using with S.C.O.P.E.

`baton-pass` is designed as a standalone, optional companion to the **S.C.O.P.E.** framework:

- **Phase 0 (Initialization):** If a project will span multiple chats, SCOPE can invoke `baton-pass` to initialize `CHATS.md` alongside `task_plan.md`.
- **Phase 3 (Scope Gate):** When a vertical slice touches more than 5 files, SCOPE's Scope Gate can invoke `baton-pass` to split the slice into parallel chat lanes.
- **Separation of concerns:** `progress.md` remains SCOPE's verification-evidence and test log; `CHATS.md` tracks who owns which paths and cross-chat requests. No `baton-pass` logic is duplicated inside SCOPE. If `baton-pass` is not installed, SCOPE works unchanged.
