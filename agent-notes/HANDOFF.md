# immersive-npc — HANDOFF log

Append-only. Newest section at the bottom. Never replace earlier sections.

---

## 2026-10-22 (AEDT): feature-gap audit (docs only)

- **Public main:** the brief said `920beb52`. That is **stale**. Current `main` = `origin/main` =
  **`f7fb4a6`** (PR #1 merge, CI workflow added on 2026-10-04). `920beb5` is its first parent and is the
  last code/docs commit before CI. Local main on ELAM matches origin and the tree was clean (verified
  after `git fetch origin`). This handoff commit sits on top.
- **Workflow runs:** the brief said zero. That is **stale**. There are **2 runs, both green**: PR run
  `37144660670` (head `92e2ca9`) and push-to-main run **`37145966080`** (head `f7fb4a6`), 2026-10-04
  05:33 / 05:54 AEDT. Local `ci-workflow` (`4a3da39`, 8 behind main) and remote
  `upload/2026-10-05/ci-workflow` are superseded copies. Do not merge them.
- **Deploy:** copy the whole `scripts/inc/` set (01..08 lua) into ALE `lua_scripts/immersive-npc/`. Use one
  directory, deploy the whole set, never leave loose copies (`/source` gotcha #15; `TRUTH_SOURCES.md`).
  `01_inc_config.lua` on the server is operator-tuned and skip-worktree'd, so don't overwrite it.
- **Gap note now exists:** `docs/FEATURE_GAP_NOTE.md`. Covers done / offline-only / missing, with file refs.
  Top gaps: in-game matrix has no recorded passes; staged content pools; live DB 349 vs repo 381 plus README
  install listing only 2 of 11 update files; ADR-011 untested live; spatial index plan-only.
- **Local gates (2026-10-22):** luacheck 0/0 (11 files), unit 64/0, integration 67/0 (run on the box, Lua
  5.2.4, because ELAM has no lua). SQL self-test OK and check_sql 12 files clean (run on ELAM, Python 3.13).
- **CI task list** (see gap note §5; none performed): (1) workflow push: done via PR #1. (2) rebase
  `ci-workflow`: not needed, owner to delete/archive it. (3) luacheck path list includes `tests`: confirmed.
  (4) confirm unit 64 / integration 67 in the CI logs: needs auth, ELAM `gh` token is 401. (5) MySQL apply
  base + all updates incl. the min_player_level migration: green, but CI never hits the ALTER branch.
  (6) re-apply idempotency: green. (7) run `workflow_dispatch` once on main and record it; this docs push
  should also trigger a push run. (8) keep the AC_REF pin / SHA-pinned actions fresh; fix ELAM `gh` auth.
- **Correction owed in `/source` (not done here):** `source/agent-notes/MOD-SUPERVISOR-QUEUE.md` line 12
  still says "main 920beb52, zero workflow runs". Its owner should append a correction (snapshot first).
