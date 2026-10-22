# FEATURE_GAP_NOTE: immersive-npc measured against spec + `/source`

**Written:** 2026-10-22 (AEDT, UTC+11). This note is docs-only and was written from a read-only audit.
**Measured at:** `main` = `origin/main` = **`f7fb4a68d00a70ca20ea4d0416f3f54fa7371439`** (verified after
`git fetch origin` on ELAM; tree clean). The note's own commit sits on top of that.
**Yardsticks:** `docs/PROJECT_PLAN.md` (frozen plan + assessor rubric A/B/C), `docs/TESTPLAN.md`,
`docs/DECISIONS.md` (ADR-001..011), `docs/SOURCES.md`, `docs/SPATIAL_INDEX_PLAN.md`, `TRUTH_SOURCES.md`,
`README.md`, `agent.md` (Project Context), `agent-notes/FEEDBACK_LOG.md`,
`agent-notes/immersive-npc-session-notes.md`. Shared truth: `G:\wow\demontold\mods\source`
(`AZEROTHCORE_GOTCHAS.md` #15, `ID_RANGES.md`, `EFFICIENCY.md` §5, `README.md`,
`agent-notes/MOD-SUPERVISOR-QUEUE.md`).

Evidence key: **LIVE** = owner observed it on the live server (recorded in FEEDBACK_LOG).
**OFFLINE** = lint / unit / mock-integration / SQL checker / CI MySQL only. **UNVERIFIED** = nobody has
shown it yet. No database was queried for this note.

---

## 0. Corrections to the brief this audit started from (verified 2026-10-22)

The brief said "main 920beb52, zero workflows, zero workflow runs; CI exists only on local branch
`ci-workflow`". That came from the queue entry at `source/agent-notes/MOD-SUPERVISOR-QUEUE.md` line 12,
written 2026-10-04, and it is **stale**:

| Claim in brief | Actual (verified) | Evidence |
|---|---|---|
| public main = `920beb52` | main = **`f7fb4a6`** (merge of PR #1, 2026-10-04 05:54 AEDT). `920beb5` is its first parent | `git log`, public API `GET /repos/rzm25/immersive-npc/branches` |
| zero workflows | **1 workflow**: `build` (`.github/workflows/build.yml`, state active) | public API `GET .../actions/workflows` |
| zero workflow runs | **2 runs, both `success`**: run `37144660670` (pull_request, head `92e2ca9`, 2026-10-04 05:33 AEDT) and run **`37145966080` (push to `main`, head `f7fb4a6`, 2026-10-04 05:54 AEDT)**. All steps in both jobs (`static-guards-and-tests`, `sql`) passed | public API `GET .../actions/runs`, `.../runs/37145966080/jobs` |
| CI only on local `ci-workflow` (4a3da39), never pushed | `ci-workflow` @ `4a3da39` still exists locally, but it was **superseded** by PR #1 (`92e2ca9`, a reworked `build.yml`). A copy of `4a3da39` was also pushed as remote branch `upload/2026-10-05/ci-workflow`. `upload/2026-10-05/main` = `f7fb4a6` | `git branch -a -vv`, `git fetch` output |
| `ci-workflow` is 6 commits behind main | 6 behind `920beb5`, **8 behind current main** (merge-base `d429fd1`) | `git rev-list --count ci-workflow..main` = 8 |
| local `origin/main` ref missing | Present after `git fetch origin`. `origin/HEAD -> origin/main` | `git branch -a` |

The queue itself already records the fix at lines 43 and 50 ("PR #1 merged into main (head f7fb4a6)").
Only line 12 still has the old snapshot. I did **not** edit `/source`. The supervisor queue should get an
appended correction from whoever owns it.

**Live DB 349 vs repo 381 lines:** the repo count of **381** is re-verified (I simulated the
DELETE-range + INSERT of every `sql/world/updates/*.sql` in filename order). The live **349** is
**UNVERIFIED since 2026-07-13** (`agent-notes/FEEDBACK_LOG.md` §"Live deploy findings", "DB had 349 lines
vs repo's 381"). The DB was deliberately not queried.

---

## 1. Local gate results (run 2026-10-22, honest)

| Gate (rubric) | Where run | Result |
|---|---|---|
| A1 `luacheck scripts/inc tests .luacheckrc` | box (Linux, luacheck 1.2.0 on Lua 5.2), clean clone of `f7fb4a6`. **ELAM has no lua/luacheck**, and nothing was installed on ELAM | **0 warnings / 0 errors in 11 files** |
| A2 `lua5.2 tests/run_tests.lua` | box, Lua 5.2.4 | **64 passed, 0 failed** |
| A3 `lua5.2 tests/integration_mock.lua` | box, Lua 5.2.4 | **67 passed, 0 failed** |
| A4 `python tools/check_sql_selftest.py` | ELAM, Python 3.13.1 | **self-test: OK** (6/6 cases, incl. 3 must-fail) |
| A5 `python tools/check_sql.py base + updates` | ELAM | **OK: 12 file(s) structurally clean** |
| A6 no `WORLD_EVENT_ON_UPDATE`/`RegisterServerEvent(13` | box grep | Pass. The only hit is a comment at `scripts/inc/06_inc_scheduler.lua:14`, not a registration |
| A7 `WorldDBQuery` only in `03` | box grep | Pass in effect. The only other hit is the "must stay engine-free" comment at `scripts/inc/02_inc_util.lua:2` |
| Real MySQL 8 apply + re-apply idempotency | **CI only** (no mysql on ELAM/box; DB out of scope) | Green in run `37145966080` (steps "Apply this module's SQL" + "Re-apply updates … compare row counts" = success) |

Note: the frozen rubric still says A2 "66 passed" and A3 "46 passed" (`docs/PROJECT_PLAN.md:38-39`). The
current counts are 64 / 67, after ADR-011 removed bucket tests and added per-player tests
(`agent-notes/immersive-npc-session-notes.md:152`). That is an expected divergence from a frozen plan. It is
recorded in the session notes, but `docs/PROGRESS.md:20-21` and `docs/TESTPLAN.md:15,27` were never updated
(see §4).

CI test counts are **not** read from the run logs: log download needs an authenticated token, and the
ELAM `gh` token returns `401 Bad credentials`. Step success is confirmed. The 64/67 figures come from the
local box run above.

---

## 2. DONE: what exists and how far it is verified

| Feature (spec / plan ref) | Where | Evidence |
|---|---|---|
| Frozen architecture: `CreateLuaEvent` heartbeat, never event 13 (PROJECT_PLAN §Architecture; gotcha #15 "Heartbeat") | `scripts/inc/06_inc_scheduler.lua` `INC.Scheduler.Init` (l.341) | OFFLINE (integration asserts 13 never registered, TESTPLAN l.28). LIVE: scripts load and emit (FEEDBACK_LOG l.14) |
| Three world tables, split lo/hi masks, `min_player_level` (rubric B1, ADR-010) | `sql/world/base/inc_base.sql`; migration `sql/world/updates/2026_07_12_00_min_player_level.sql` | OFFLINE + CI MySQL apply. LIVE: "SQL imported clean … `min_player_level` column present" (FEEDBACK_LOG l.67-69) |
| Data loaders, atomic swap, enUS-only (ADR-005), `WorldDBQuery` only here (A7) | `scripts/inc/03_inc_data.lua` (enUS filter l.132) | OFFLINE |
| Per-entry creature registry (events 36/37) + one-grid-search-per-player seed (commit 9c08249) | `scripts/inc/04_inc_registry.lua` (`SeedFromPlayers` l.99, `GetCreaturesInRange` l.109) | OFFLINE. The seed fix is **not** live-confirmed (FEEDBACK_LOG l.70-75 records the problem and the code fix only) |
| Player tracking 3/4/27/47, lazy 19-slot equip scan (ADR-001), level on track (ADR-010) | `scripts/inc/05_inc_players.lua` (`updateLocation` l.122, cadence reset l.137-138) | OFFLINE. LIVE only indirectly (emits happen) |
| **Per-player emission model** (ADR-011): due sweep, escalating `PlayerCadenceMs`, `RetryBackoffMs`, `MaxEmitsPerTick` | `scripts/inc/06_inc_scheduler.lua` `emitForPlayer` l.235, `tick` l.276; config `scripts/inc/01_inc_config.lua:82-98` | OFFLINE (integration: multi-emit/escalation/arrival/budget). **No live result recorded** after the 2026-07-14 rewrite |
| Final validation player+NPC, optional LoS/facing (B4) | `06` `validatePlayer` l.166, `validateNpc` l.177 (LoS l.191, facing l.194) | OFFLINE |
| GM commands `.inm status/where/force/reload/cooldown clear/stats/debug`, console-nil guard (ADR-009) | `scripts/inc/07_inc_commands.lua` (handler l.118) | OFFLINE. LIVE: `.inm force self` works (FEEDBACK_LOG l.14, l.26-31) |
| Boot / reload / state-close / `TrackOnline` (ADR-007, ADR-009) | `scripts/inc/08_inc_main.lua` | OFFLINE. LIVE: boot after the deploy fix is implied, not recorded as a test pass |
| Engine pinned + every event id/method verified vs `azerothcore/mod-ale@1cb86c9` (ADR-003 addendum) | `docs/SOURCES.md` l.9-19, l.60-120 | Verified against source, matching `/source` gotcha #15. Owner's **exact** ALE commit still UNVERIFIED (SOURCES.md l.30-34, S1) |
| Content: 381 lines across 8 locations / 9 roles | `sql/world/updates/*.sql` | OFFLINE count (this audit). LIVE: 225 lines confirmed at one point (FEEDBACK_LOG l.15). See §3 for staging |
| Eligibility profiling (named Darkshire/Dalaran NPCs, Dalaran factions, broad vendor sweep) via `creature.id1` | `sql/world/updates/2026_07_12_00_eligibility.sql` (id1 note l.14-15, vendor sweep l.56-62) | LIVE: imported; `id1` confirmed as the entry column; vendor sweep = 4366 rows (FEEDBACK_LOG l.67-75) |
| ID registry: 9506xx reserved, v1 consumes zero custom IDs | `source/ID_RANGES.md` l.23 (+ changelog l.337); `TRUTH_SOURCES.md:12-13`; `sql/verify_ids.sql` header | Verified: the `/source` row matches the repo. Line ids 1-1399 are the module's own table keys, not world IDs |
| Deploy = copy the whole `scripts/inc/` (01..08) into ALE `lua_scripts/immersive-npc/` | `TRUTH_SOURCES.md:11`; `source/AZEROTHCORE_GOTCHAS.md` #15 (l.369-381) | LIVE: the deploy break from a partial copy (2026-07-13) was fixed by the whole-set-in-one-subdir rule (FEEDBACK_LOG l.79-83) |
| CI: `build` workflow (luacheck + unit + mock integration on Lua 5.2; SQL self-test + check; MySQL 8 apply over pinned AC base schema `a650258…`; re-apply with row-count equality) | `.github/workflows/build.yml` on main | **Green on main** (run 37145966080) |

---

## 3. MISSING vs spec / stated targets

### 3a. Content pools are STAGED below the targets (owner-requested)
Counts below come from simulating the SQL; targets are the ones stated in the repo.

| Pool | Now | Target | Ref |
|---|---|---|---|
| Vendors (role 4, all locations) | **42** | ~200 | `sql/world/updates/2026_07_12_01_vendor_lines.sql:10-12`; FEEDBACK_LOG l.51 |
| Sunreaver (role 65536) | **26** (18 identity + 8 to-Alliance) | 50 + 20 opposing | `2026_07_12_02_dalaran_factions.sql:16-17`; FEEDBACK_LOG l.53 |
| Violet Hold (role 131072, level 75+) | **20** | 50 | same file l.16-17; FEEDBACK_LOG l.56 |
| Sky-Reaver (role 262144) | **24** (12 + 12 to-Alliance) | 20 + 40 opposing | same file; FEEDBACK_LOG l.58 |
| Skybreaker (role 524288) | **24** (12 + 12 to-Horde) | 20 + 40 opposing | same file; FEEDBACK_LOG l.60 |
| Darkshire (loc 8, CITIZEN) | **42** | 50 | `2026_07_12_03_darkshire_topup.sql:6`; FEEDBACK_LOG l.41 |

The session notes list "fill each new pool to its target" as **Next** (`immersive-npc-session-notes.md:129`).
That has not been done. It is gated on the owner tuning tone in `docs/CONTENT_LINES.md` first (FEEDBACK_LOG
l.99-101).

### 3b. Spatial index: plan only
`docs/SPATIAL_INDEX_PLAN.md:3` says "design, not yet built". `selectNpc` still does an O(R) full scan
(`scripts/inc/06_inc_scheduler.lua:85-91`, `pairs(INC.Registry.ForLocation(loc.id))`). The plan's trigger is
"ship only when `.inm status` shows large hub registries" (SPATIAL_INDEX_PLAN §9). `EFFICIENCY.md` §5 names
the vendor sweep (~1500 hooked entries) as the one quantity that scales badly. No ADR-012 and no tests yet
(plan §7-8).

### 3c. Rubric section C / TESTPLAN in-game matrix: nothing recorded as passed
`docs/TESTPLAN.md:38-50`: every row (1-7, L1-L4) is still ☐. Definition of done (`PROJECT_PLAN.md:64`)
needs C recorded pass, so **v1 is not "done" by its own rubric**. Partial live evidence exists only in
FEEDBACK_LOG (force works, SQL import, deploy fix). None of it is entered against a TESTPLAN row, and none of
it covers C3 (gear swap with no relog), C5 (lifecycle abuse), C6 (grid churn), C7/L1-L4 (load, zero-query
soak).

### 3d. Live re-import / DB drift
The live DB had 349 of 381 lines (FEEDBACK_LOG l.76-78). The fix ("re-import ALL updates") is not recorded
as done. Current live state is UNVERIFIED (DB out of scope).

### 3e. Phase 7 (v2) / Phase 8 (v3)
`docs/PROGRESS.md:15-16`: area-ID districts, `TRIGGER_EVENT_ON_TRIGGER` (24) curated moments, and the v3 addon
layer (`ADDON_EVENT_ON_MESSAGE` 30) are not started (`docs/SOURCES.md:78-79` marks both "· v2/v3"). The
"200+ lines" item is numerically exceeded (381), but by staged pools rather than the v2 plan. LoS/facing
gates are wired but default off (`01_inc_config.lua:102-103`) and have never been live-tested.

### 3f. Scope additions with no ADR
Locations 7 (Dalaran) and 8 (Darkshire), plus roles VENDOR/SUNREAVER/VIOLET_HOLD/SKYREAVER/SKYBREAKER,
extend the spec's "six faction-hub cities" (`PROJECT_PLAN.md:10`). They are recorded in FEEDBACK_LOG l.62-64
and session notes l.122-126 only. `DECISIONS.md` says "every deviation from the build spec" gets an ADR
(l.3-5). Only the level gate got one (ADR-010).

### 3g. Small code-level gaps (no fix made; docs-only task)
- **Dead reason codes after ADR-011:** `LOCATION_COOLDOWN` and `PLAYER_COOLDOWN` are listed
  (`06_inc_scheduler.lua:42-48`, `07_inc_commands.lua:88-92`) but nothing produces them any more. Rubric B5
  "all 15 reason codes" therefore holds only nominally. `GLOBAL_COOLDOWN` is now returned only when
  `Enable=false` (`06:318`), which is a misleading name.
- **Unenforced columns:** location `min_interval_ms` / `max_lines_per_10min` are still loaded
  (`03_inc_data.lua:33,54-55`) but no longer enforced. This is documented in ADR-011 "Trade-off".
- **`sql/verify_ids.sql`** checks only the 6 seed guard entries. It does not cover the Dalaran/Darkshire/
  faction/vendor profiles added by the eligibility SQL.
- **CI never exercises the ALTER branch** of the min_player_level migration. On a fresh base schema the
  column already exists (from `inc_base.sql`), so the migration takes the `DO 0` path. The "existing DB"
  path was proven only by the live import (FEEDBACK_LOG l.69).

---

## 4. UNTESTED / doc drift (offline-verified only, or docs disagree with code)

| Item | Ref | Status |
|---|---|---|
| ADR-011 per-player cadence feels right at ~250 bots | ADR-011; README l.68-72 | OFFLINE only. Owner tuning of `PlayerCadenceMs`/`MaxEmitsPerTick` is not recorded |
| `SeedFromPlayers` O(players) fix | `04_inc_registry.lua:99-109`; FEEDBACK_LOG l.70-75 | OFFLINE only |
| Owner's exact ALE commit (S1) | `docs/SOURCES.md:30-34,53` | UNVERIFIED |
| Zone/guard entries for the 6 capitals | `docs/SOURCES.md:130-133`; `docs/design.md` "Guessed" | Partly LIVE (emits in Stormwind). Other hubs UNVERIFIED |
| README Install lists only 2 of the 11 update files | `README.md:22-27` | **Drift**. An operator following README misses Dalaran/Darkshire/expansion/eligibility/min-level/vendor/faction content. This could explain the 349 vs 381 gap |
| README boot-line sample (6 locations, 36 lines, tick=5000ms) | `README.md:42` | Drift (8 locations, 381 lines, default tick 3000) |
| README command help says "tokens" and "cooldowns/buckets" | `README.md:89,93` | Drift (buckets removed by ADR-011; `.inm status` shows tick/budget/cadence, `07:27-53`) |
| TRUTH_SOURCES "Seeded content" = locations 1-6, 6 guard profiles, 36 lines | `TRUTH_SOURCES.md:37-40` | Drift (8 locations, 9 roles, 381 lines) |
| PROGRESS / TESTPLAN counts 66/46, "buckets", Eluna pin | `docs/PROGRESS.md:13,20-23`; `docs/TESTPLAN.md:15,27` | Drift (64/67, ALE pin, per-player) |
| design.md "5 s heartbeat … token-gated to ~1-2/min", "global bucket" | `docs/design.md:17-18,27` | Drift (pre-ADR-011) |
| CONTENT_GUIDE "seed set is 36 lines (all GUARD role)" | `docs/CONTENT_GUIDE.md:61` | Drift |
| `.luacheckrc` header cites Eluna pin `e36707d` | `.luacheckrc:13-14` | Drift (ALE `1cb86c9`); comment only |
| agent.md Project Context: working dir `/workspaces/sandyb/...`, `.reload eluna`, CI "push the branch … cmake build" | `agent.md:17-32,134-138,240,277` | Template/sandbox-era wording. Env is now ELAM `G:\wow\demontold\mods\...` and the real deploy is the subdir rule |
| Session notes "Handoff state (Session 2)" says CI commit `5558460` could not be pushed | `immersive-npc-session-notes.md:157-161` | Superseded by PR #1 / green run (§0) |

---

## 5. Tasks for a real green CI run

Status: **a real green run already exists on `main`** (run `37145966080`, push of `f7fb4a6`, 2026-10-04 05:54
AEDT). The brief's premise ("zero runs, workflow only on local `ci-workflow`") is outdated (§0). The list
below is kept as the checklist to confirm and keep CI green. **None of these were performed by this audit.**

1. ~~Push the workflow with a workflow-scoped token or via the GitHub UI.~~ **Done** via PR #1
   (`92e2ca9`, merged as `f7fb4a6`). No `workflow`-scope push is needed any more.
2. ~~Rebase `ci-workflow` onto main.~~ **Not needed.** `ci-workflow` (`4a3da39`, 8 behind main) and remote
   `upload/2026-10-05/ci-workflow` are superseded backups. Owner decision: delete both, or keep them as
   archive. Do **not** merge `ci-workflow`: its older `build.yml` would conflict with main's.
3. Confirm the luacheck path list includes tests. **Confirmed in file:** `build.yml` runs
   `luacheck scripts/inc tests .luacheckrc` (job `static-guards-and-tests`). Locally 0/0 across 11 files.
4. Confirm test counts **unit 64 / integration 67** pass on ubuntu + lua5.2. The step is green in CI, but the
   counts were confirmed only locally (box, Lua 5.2.4). To confirm in CI: open run 37145966080 → job
   `static-guards-and-tests` → steps "Unit tests" / "Integration harness" and check the
   `64 passed, 0 failed` / `67 passed, 0 failed` lines. This needs a logged-in browser or a valid token; the
   ELAM `gh` token is 401.
5. MySQL apply of base + all updates, including the MySQL-8-safe `min_player_level` migration. **Green in
   CI** (step "Apply this module's SQL"). Gap: CI applies over a fresh schema, so the migration's ALTER
   branch is never hit (§3g). Optional hardening: an extra CI step that creates the pre-ADR-010
   `immersive_npc_chat_line` (without the column) and then applies the migration twice.
6. Re-apply idempotency. **Green in CI** (step "Re-apply updates … compare row counts", `test "$before" =
   "$after"`).
7. Trigger `workflow_dispatch` and get a green run on main. The workflow supports `workflow_dispatch`, but
   no manual run exists yet (both runs are push/PR). This docs commit is a push to `main`, and the workflow
   has no `paths-ignore`, so it should start a fresh push run on the new head. Check its result.
8. Ongoing: keep the AC base-schema pin (`AC_REF a65025872971271b497aa0396a678adbee6def0a` in `build.yml`)
   fresh, keep actions pinned by SHA, and fix the `gh` auth on ELAM so future agents can read logs.

---

## 6. Top gaps (priority order)

1. **In-game matrix (rubric C / TESTPLAN rows 1-7, L1-L4) has zero recorded passes**, so v1 is not done by its
   own definition (`PROJECT_PLAN.md:64`, `TESTPLAN.md:38-50`).
2. **Content pools staged below target:** vendors 42/200, Sunreaver 26/70, Violet Hold 20/50, Sky-Reaver
   24/60, Skybreaker 24/60, Darkshire 42/50 (§3a).
3. **Live DB drift (349 vs 381, as of 2026-07-13) plus a README Install that lists only 2 of 11 update files**
   (`README.md:22-27`). An operator can't reproduce the repo state from the README.
4. **ADR-011 per-player model and the `SeedFromPlayers` fix are offline-only.** No live result after the
   2026-07-14 rewrite.
5. **Spatial index is plan-only** (`SPATIAL_INDEX_PLAN.md:3`). `selectNpc` is O(R) while the vendor sweep
   hooks ~1500 entries (`EFFICIENCY.md` §5).

Also: doc drift across README/TRUTH_SOURCES/PROGRESS/TESTPLAN/design/CONTENT_GUIDE (§4); two dead reason
codes (§3g); no ADR for the Dalaran/Darkshire/role scope additions (§3f); the stale queue line 12 in `/source` (§0).
