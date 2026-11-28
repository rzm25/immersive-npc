# lua-immersive-npc-chat

Immersive, server-authoritative NPC ambience for **AzerothCore WotLK 3.3.5a**, written
entirely in **Lua** for the **Eluna / ALE** engine. Guards and citizens in the six
faction-hub cities and other configured locations occasionally make short, lore-friendly, context-aware remarks about a
nearby player — their race, class, faction, and *visible equipment* — as real NPC chat.
Rare and delightful, never spammy, near-zero server cost. Human players only when ALE exposes bot detection.

No worldserver core patch. No client patch (v1). Works on an unmodified client.

## Requirements

- An AzerothCore 3.3.5a server running **ALE — AzerothCore Lua Engine**
  ([`azerothcore/mod-ale`](https://github.com/azerothcore/mod-ale)). Lua-only — nothing to
  compile. Event IDs + method names are verified against ALE `@1cb86c9`; see
  [docs/SOURCES.md](docs/SOURCES.md). If your ALE commit differs, a wrong event id fails
  **silently** in Lua, so re-check SOURCES.md against your build (workspace gotcha #1).
- Lua **5.2** (ALE). The scripts and unit tests assume 5.2 (`bit32`).

## Install

1. **Back up the world DB, then import the world SQL.** For a fresh installation,
   run from the repository root and substitute your actual world database name.
   There are **11 updates**, not just the first two seeds. Run base first, then
   every update in filename order; stop if any import fails:

   ```bash
   set -e
   export LC_ALL=C
   WORLD_DB=acore_world
   mysql "$WORLD_DB" < sql/world/base/inc_base.sql
   for file in sql/world/updates/*.sql; do
     printf 'Applying %s\n' "$file"
     mysql "$WORLD_DB" < "$file"
   done
   mysql "$WORLD_DB" < sql/verify_ids.sql
   ```

   On an existing installation, inventory what is already applied and review
   only the missing updates. Seeds replace their owned ID ranges, so preserve any
   local edits before replaying them. `verify_ids.sql` is a read-only profile
   check; investigate missing entries before changing a seed.

2. **Deploy all eight scripts as one set** to `<ALE.ScriptPath>/immersive-npc/`
   (typically `lua_scripts/immersive-npc/`). Keep the `01_` through `08_`
   prefixes. ALE searches recursively and rejects duplicate basenames, so
   check the entire script tree before loading. If an earlier install left loose
   duplicates, back them up **outside** `ALE.ScriptPath` before adding the new
   set. Do not deploy into the script root or stage a duplicate set anywhere
   under that root. Confirm `ALE.Enabled = true` in `mod_ale.conf`.

3. **Restart worldserver** for deployment. Use `.reload ale` only for development.
   Check the `[inm] ... loaded` line for counts and skipped rows, then verify as
   a real player in a configured hub (or use `.inm force self` as a GM). See
   [docs/TESTPLAN.md](docs/TESTPLAN.md) for the in-game checks. Offline tests
   do not establish that a live database has all the seeds.

## Configuration

The module's own settings are the Lua table `INC.Config` in
[scripts/inc/01_inc_config.lua](scripts/inc/01_inc_config.lua) (there is no per-module
`.conf`). Edit it and reload — `.inm reload` re-clamps the in-memory config and reloads the
DB content without a restart; editing the *file* needs `.reload ale`. (ALE's *engine*
config is `mod_ale.conf`.) Key values (all clamped on load):

| Key | Default | Meaning |
|---|---|---|
| `Enable` | `true` | master switch |
| `SchedulerTickMs` | 3000 | heartbeat period — how often the per-player sweep runs (≥1000) |
| `PlayerCadenceMs` | `{30000,150000,300000,600000}` | **per-player** gap before a player's next line, escalating by how many they've heard this visit (last repeats). Arrival = due immediately. |
| `RetryBackoffMs` | 4000 | a due player with no NPC in range yet is rechecked this soon |
| `MaxEmitsPerTick` | 25 | emissions allowed per heartbeat (bounds a mass-arrival burst; 1..500) |
| `NpcCooldownMs` | 90000 | an NPC won't speak again this soon (anti-repeat; ≥5000) |
| `LineCooldownMs` / `CooldownGroupMs` | 1800000 / 600000 | per-player per-line / per-category anti-repeat |
| `MaxCandidateSearchRadius` | 30.0 | candidate NPC pre-filter radius = "near an NPC" (5..60) |
| `RequireLineOfSight` / `RequireNpcFacingPlayer` | false / false | extra final-validation gates |
| `AllowPersonalWhispers` | true | allow `chat_mode=1` whisper lines |
| `Debug` | false | per-attempt trace logging |

> **Pacing is per-player, not server-wide (ADR-011).** A player is greeted on arrival, then
> hears lines on their own escalating cadence, so a hub with hundreds of players can greet them
> all while each individual hears lines only rarely. Turn frequency up/down with `PlayerCadenceMs`;
> `MaxEmitsPerTick` caps total load. (The old global/location throttles + `PopulationScaling` were
> removed — the per-city `min_interval_ms`/`max_lines_per_10min` columns are no longer enforced.)

## Tables (world DB)

- `immersive_npc_chat_location` — the six hubs (map/zone/area, pacing caps). `id` < 32.
- `immersive_npc_chat_npc_profile` — which creature entries speak, their role mask,
  speak distance, whisper permission.
- `immersive_npc_chat_line` — the content: masks (class/race/team/location/role, ALL-of
  item tags, min quality), cooldown group, weight, chat mode, text.

Bit-constant values are documented in the header of `sql/world/base/inc_base.sql`
(mirrored from `scripts/inc/02_inc_util.lua`, the single source of truth) and in
[docs/CONTENT_GUIDE.md](docs/CONTENT_GUIDE.md).

## GM commands (rank ≥ 2)

```
.inm status              counts, tokens, tracked players, per-location line rate
.inm where               your map/zone/area, matched location, nearby registry NPCs + distances
.inm force [self]        one attempt now (still final-validated); reports the outcome/reason
.inm reload              re-clamp config + reload DB content (atomic; no restart)
.inm cooldown clear      reset all cooldowns/buckets
.inm stats               the 15 failure-reason counters (the tuning instrument)
.inm debug on|off        per-attempt trace logging
```

## Adding content

Add rows to `immersive_npc_chat_line`, run `python3 tools/check_sql.py <file>`, import,
`.inm reload`. New lines/locations and profile-attribute edits go live on reload. See
[docs/CONTENT_GUIDE.md](docs/CONTENT_GUIDE.md) for tone rules and mask semantics.

## Known limitations (v1)

- **enUS only.** The `locale` column exists; only `enUS` rows load (ADR-005).
- **Cooldowns are memory-only** — they reset on script reload / server restart (by design).
- **No unequip event exists**, so equipment is *lazy-scanned* per attempt rather than
  cached — always correct, and a client spam-swapping gear costs nothing (ADR-001).
- **Adding a brand-new profiled creature `entry` needs a full `.reload ale`**, not just
  `.inm reload` — ALE can't hot-register a new creature hook (ADR-007). Editing an existing
  profile's attributes, or its lines/locations, works live via `.inm reload`.
- **`.reload ale` is dev-only** (per ALE's docs); connected players get no login event on
  reload, but Boot's `TrackOnline()` re-tracks them anyway. Use a full restart for
  production / final testing.
- **Guard entries + zone IDs are best-effort** and must be verified on your DB
  (`sql/verify_ids.sql`, `.gps`, `.inm where`). A wrong one is inert, not fatal.

## Development / testing

```bash
luacheck scripts/inc tests .luacheckrc     # lint (0 warnings; no implicit globals)
lua5.2 tests/run_tests.lua                  # pure-Lua unit tests (engine-free)
lua5.2 tests/integration_mock.lua          # offline mock-engine integration harness
python3 tools/check_sql_selftest.py         # prove the SQL checker can fail
python3 tools/check_sql.py sql/world/base/*.sql sql/world/updates/*.sql
```

The [GitHub Actions workflow](.github/workflows/build.yml) is manual-only. It runs the
same tests plus a disposable MySQL apply of the schema and seeds; it does not deploy.
See [docs/](docs/) for design decisions, sources and acceptance checks.
