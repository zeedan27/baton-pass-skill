# Worked Example: Cross-Module Error Handoff

This walkthrough demonstrates `C01-planner` setting up two parallel feature chats (`C02-auth-api` and `C03-ui-forms`), `C03` hitting a 500 error in `C02`'s module, handing it off via Request `R1`, and resuming cleanly.

---

## Step 1: `C01-planner` Creates the Plan and Spawns Lanes

`C01-planner` finishes specifying the login feature and sees two independent file sets (`src/auth/**` and `src/ui/forms/**`). It initializes `CHATS.md` and outputs paste-ready briefs for `C02` and `C03`.

### `CHATS.md` after Step 1

```markdown
<!-- format: v1 -->
# Parallel Chats Registry

## Active chats
| ID | Name | Status | Owns (paths) | Current task |
|---|---|---|---|---|
| C01 | planner | idle | docs/**, task_plan.md | Spec complete; monitoring lanes |
| C02 | auth-api | active | src/auth/**, tests/auth/** | Build POST /auth/login & JWT refresh |
| C03 | ui-forms | active | src/ui/forms/**, tests/ui/** | Build LoginForm component & validation |

## Requests (cross-chat inbox)
| # | From -> To | Issue | Status |
|---|---|---|---|

## Log (append-only)
- C01 2026-11-12 done: created auth + UI spec and split C02/C03 lanes (task_plan.md)
```

---

## Step 2: `C03-ui-forms` Hits a Cross-Module Error

While testing the empty-submit state of `<LoginForm />`, `C03-ui-forms` sees `POST /auth/login` throw an unhandled `500 Internal Server Error` in `src/auth/login.ts` instead of returning `400 Bad Request`.

Because `src/auth/login.ts` belongs to `C02-auth-api`, **`C03` does not edit `src/auth/login.ts`**. Instead, it appends `R1` to `CHATS.md` and updates its own status to `blocked (R1)`.

### `CHATS.md` after Step 2

```markdown
<!-- format: v1 -->
# Parallel Chats Registry

## Active chats
| ID | Name | Status | Owns (paths) | Current task |
|---|---|---|---|---|
| C01 | planner | idle | docs/**, task_plan.md | Spec complete; monitoring lanes |
| C02 | auth-api | active | src/auth/**, tests/auth/** | Build POST /auth/login & JWT refresh |
| C03 | ui-forms | blocked (R1) | src/ui/forms/**, tests/ui/** | Waiting on R1 (/auth/login empty body 500) |

## Requests (cross-chat inbox)
| # | From -> To | Issue | Status |
|---|---|---|---|
| R1 | C03 -> C02 | POST /auth/login returns 500 instead of 400 on empty JSON body `{}` (src/auth/login.ts:28) | open |

## Log (append-only)
- C01 2026-11-12 done: created auth + UI spec and split C02/C03 lanes (task_plan.md)
- C03 2026-11-12 note: filed R1 for C02 on /auth/login 500 error (CHATS.md)
```

### Exact Message `C03-ui-forms` Gives the User

> I hit an unhandled 500 in `src/auth/login.ts:28` when submitting an empty JSON body `{}`. Since `src/auth/**` is owned by `C02-auth-api`, I logged Request `R1` in `CHATS.md` rather than editing it here.
>
> **Open `C02-auth-api` and tell it: `check request R1`.**

*(If `C02-auth-api` hasn't been opened in a window yet, `C03` also provides the full startup brief for `C02` below.)*

### Brief for `C02-auth-api` (if starting fresh)

```markdown
You are chat **C02-auth-api**.

1. **First step:** Read `CHATS.md` in the project root and update row `C02` to `Status: active` before doing anything else. Check `## Requests` for any `open` item addressed to `C02`.
2. **Goal:** Implement `POST /auth/login` and JWT refresh token rotation, and resolve open request `R1`.
3. **Scope:**
   - **Owns (may edit):** `src/auth/**, tests/auth/**`
   - **Must NOT touch:** `src/ui/**, docs/**`
4. **Key context:**
   - See `R1` in `CHATS.md`: `POST /auth/login` throws 500 on empty body `{}` at `src/auth/login.ts:28`; `C03-ui-forms` expects `400 { error: "invalid_credentials" }`.
5. **Handoff rule:** If you hit an error or need a change outside your owned paths, do NOT fix it yourself. Append a request `R<n>` in `CHATS.md` under `## Requests (cross-chat inbox)`, set your status to `blocked (R<n>)` if needed, and tell me: `"Open <TargetID>-<name> and tell it: check request R<n>."`
6. **Definition of done:** All tests in `tests/auth/` pass, including empty-body 400 validation.
7. **On completion:** Append `- C02 2026-11-12 done: <one-line outcome> (<key file or commit>)` to `## Log` in `CHATS.md` and set your row status to `idle` or `done`.
```

---

## Step 3: `C02-auth-api` Resolves `R1`

The user switches to `C02-auth-api` and types `check request R1`. `C02` reads `CHATS.md`, sees `R1`, adds guard validation in `src/auth/login.ts`, runs `tests/auth/login.test.ts`, updates `R1`, and logs completion.

### `CHATS.md` after Step 3

```markdown
<!-- format: v1 -->
# Parallel Chats Registry

## Active chats
| ID | Name | Status | Owns (paths) | Current task |
|---|---|---|---|---|
| C01 | planner | idle | docs/**, task_plan.md | Spec complete; monitoring lanes |
| C02 | auth-api | idle | src/auth/**, tests/auth/** | Completed login & JWT refresh |
| C03 | ui-forms | blocked (R1) | src/ui/forms/**, tests/ui/** | Waiting on R1 (/auth/login empty body 500) |

## Requests (cross-chat inbox)
| # | From -> To | Issue | Status |
|---|---|---|---|
| R1 | C03 -> C02 | POST /auth/login returns 500 instead of 400 on empty JSON body `{}` (src/auth/login.ts:28) | resolved (returns 400 with field errors in src/auth/login.ts) |

## Log (append-only)
- C01 2026-11-12 done: created auth + UI spec and split C02/C03 lanes (task_plan.md)
- C03 2026-11-12 note: filed R1 for C02 on /auth/login 500 error (CHATS.md)
- C02 2026-11-12 done: resolved R1 empty-body 400 check and finished JWT refresh (src/auth/login.ts)
```

`C02` tells the user: `R1 is resolved. Open C03-ui-forms and tell it: R1 is resolved, continue.`

---

## Step 4: `C03-ui-forms` Resumes and Completes

The user tells `C03-ui-forms`: `R1 is resolved, continue.` `C03` reads `CHATS.md`, sees `R1` is `resolved`, finishes the form error states, and marks its row `done`.

### `CHATS.md` after Step 4

```markdown
<!-- format: v1 -->
# Parallel Chats Registry

## Active chats
| ID | Name | Status | Owns (paths) | Current task |
|---|---|---|---|---|
| C01 | planner | idle | docs/**, task_plan.md | Spec complete; monitoring lanes |
| C02 | auth-api | done | src/auth/**, tests/auth/** | Completed login & JWT refresh |
| C03 | ui-forms | done | src/ui/forms/**, tests/ui/** | Completed LoginForm & error states |

## Requests (cross-chat inbox)
| # | From -> To | Issue | Status |
|---|---|---|---|
| R1 | C03 -> C02 | POST /auth/login returns 500 instead of 400 on empty JSON body `{}` (src/auth/login.ts:28) | resolved (returns 400 with field errors in src/auth/login.ts) |

## Log (append-only)
- C01 2026-11-12 done: created auth + UI spec and split C02/C03 lanes (task_plan.md)
- C03 2026-11-12 note: filed R1 for C02 on /auth/login 500 error (CHATS.md)
- C02 2026-11-12 done: resolved R1 empty-body 400 check and finished JWT refresh (src/auth/login.ts)
- C03 2026-11-12 done: finished LoginForm validation and empty-submit test (src/ui/forms/LoginForm.tsx)
```
