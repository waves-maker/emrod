# Reconstruction audit — Apocalypse City

## Scope and baseline

- Repository: `waves-maker/emrod`
- Baseline branch: `master`
- Baseline commit: `6794a61d4d2d1efdc5a8002bd0fd05ac2a06f516`
- Working branch: `reconstruction/apocalypse-city`
- Restore branch: `backup/pre-reconstruction-2026-12-22`
- Upstream parent recorded by GitHub: `pret/pokeemerald`
- Project identity: Pokémon Emerald decompilation (GBA), not an RPG Maker project.

The working branch is created from the current `master` HEAD. The restore branch is retained unchanged. The upstream relationship is verified from GitHub repository metadata; equivalence of the fork's current tree to a particular historical upstream revision has not yet been established.

## Architecture verified so far

| Concern | Observed location | Notes |
|---|---|---|
| Build | `Makefile`, `INSTALL.md`, `.github/workflows/build.yml` | GNU Make; ARM toolchain; target ROM is `pokeemerald.gba`. |
| Runtime / boot | `src/main.c`, `src/intro.c`, `src/main_menu.c` | C code for the GBA runtime and menus. |
| New game | `src/new_game.c`, `src/starter_choose.c` | New-save initialization and starter flow. Must preserve save initialization invariants. |
| Pokémon data / creation | `include/constants/species.h`, `src/pokemon.c`, `src/data/` | Species constants and core Pokémon creation/data code. |
| Battles | `src/battle_setup.c`, `src/battle_main.c`, `src/battle_script_commands.c` | Trainer and wild battle setup/runtime. |
| Event scripts | `data/event_scripts.s`, `data/scripts/*.inc`, `src/script.c`, `src/scrcmd.c` | Assembler event scripts and C script VM/commands. |
| Maps / events | `data/maps.s`, `data/map_events.s`, `data/maps/`, `data/maps/map_groups.json` | Map headers, connections, layouts, object events and scripts are distributed across generated/include files. |
| Trainers | `include/constants/trainers.h`, `include/constants/opponents.h`, `src/data/` | Trainer IDs/constants are in headers; exact party data include files still need mapping. |
| Save system | `src/save.c`, `src/load_save.c`, `src/new_game.c` | Flash-sector save slots; avoid structural save-block changes without a migration plan. |

## Map reuse candidates

The map catalog contains the original Hoenn towns and facilities, including:
- Rustboro, Dewford, Mauville, Lavaridge, Petalburg, Fortree, Mossdeep, Sootopolis and Ever Grande.
- Existing Pokémon Centers, Marts, Gyms and Ever Grande League rooms.
- Abandoned Ship and other ruin/dungeon maps that may support the disaster setting.

The catalog alone does not prove that these locations can be connected into one city without editing map headers, map connections, warps, object events and map scripts. Those relationships must be traced before map edits.

## Safety and implementation constraints

1. Keep all work on `reconstruction/apocalypse-city`; never commit to `master`.
2. Preserve the restore branch.
3. Do not globally rewrite trainer levels until every trainer-party representation and battle-generation path has been identified.
4. Do not add a random party generator until species bounds, egg/invalid species handling, move legality, ability selection, held-item policy and party insertion APIs are verified.
5. Prefer existing map assets and map scripts; validate every warp and event prerequisite.
6. Keep save-block layout unchanged unless absolutely necessary.
7. Do not claim a ROM build or in-game test until it has actually run in an environment with the required toolchain and assets.

## Next audit steps

- Identify all trainer party data files and macros, including multi-trainer, rematch, Frontier and scripted battle paths.
- Trace the full new-game sequence and determine the safest point to replace the starter-only setup with six generated level-50 Pokémon.
- Enumerate the eight Gym maps, leaders, Elite Four and Champion, and inspect party structures and level fields.
- Trace map group/header/connection/warp definitions and select a compact set of connected city districts.
- Inspect existing build workflow and tool requirements; run a baseline build before gameplay changes when a build environment is available.
- Design progression flags and a concise event graph before replacing story scripts.

## Status

This commit records the first repository audit only. No gameplay, trainer, map, save, or battle code has been modified yet. Compilation and emulator tests have not yet been run.
