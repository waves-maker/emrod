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
| New game | `src/new_game.c`, `src/starter_choose.c`, `data/maps/InsideOfTruck/map.json` | `NewGameInitData()` clears the party, sets party count to zero and warps into the truck; starter selection is a separate flow. The replacement team must be inserted after party reset and before the player reaches a battle, while preserving all other initialization. |
| Pokémon data / creation | `include/constants/species.h`, `src/pokemon.c`, `src/data/` | Species constants and core Pokémon creation/data code. |
| Battles | `src/battle_setup.c`, `src/battle_main.c`, `src/battle_script_commands.c` | Trainer and wild battle setup/runtime. |
| Event scripts | `data/event_scripts.s`, `data/scripts/*.inc`, `src/script.c`, `src/scrcmd.c` | Assembler event scripts and C script VM/commands. |
| Maps / events | `data/maps.s`, `data/map_events.s`, `data/maps/`, `data/maps/map_groups.json` | Map headers, connections, layouts, object events and scripts are distributed across generated/include files. |
| Trainers | `include/constants/trainers.h`, `include/constants/opponents.h`, `src/data/trainers.h`, `src/data/trainer_parties.h` | Trainer records point to party arrays; party arrays contain actual `.lvl`, `.species`, IV and move data. A source scan counted 855 trainer definitions, 854 party arrays and 1,825 Pokémon entries. The 1,825 `.lvl` fields in this file are now all set to 50 on the reconstruction branch. Battle Frontier facilities use separate data structures and level-scaling rules; they remain to be audited independently. |
| Save system | `src/save.c`, `src/load_save.c`, `src/new_game.c` | Flash-sector save slots; avoid structural save-block changes without a migration plan. |

## Map reuse candidates

The map catalog contains the original Hoenn towns and facilities, including:
- Rustboro, Dewford, Mauville, Lavaridge, Petalburg, Fortree, Mossdeep, Sootopolis and Ever Grande.
- Existing Pokémon Centers, Marts, Gyms and Ever Grande League rooms.
- Abandoned Ship and other ruin/dungeon maps that may support the disaster setting.

The catalog alone does not prove that these locations can be connected into one city without editing map headers, map connections, warps, object events and map scripts. Gym map JSON files directly contain leader and trainer object events, scripts and warp destinations. Those relationships must be traced before map edits.

## Safety and implementation constraints

1. Keep all work on `reconstruction/apocalypse-city`; never commit to `master`.
2. Preserve the restore branch.
3. The 1,825 standard trainer party entries are normalized to level 50. Separate Battle Frontier formats and dynamically generated battles remain outside that change.
4. New-game initialization now creates six distinct random species at level 50 through `CreateMon`, from the 386 standard Kanto/Johto/Hoenn species (excluding obsolete Unown placeholders, Egg and None), and sets seen/caught Pokédex flags. `CreateMon` initializes OT, experience, moves, IVs, met data and stats. The insertion is after the truck warp so met location is valid.
5. Prefer existing map assets and map scripts; validate every warp and event prerequisite.
6. Keep save-block layout unchanged unless absolutely necessary.
7. Do not claim a ROM build or in-game test until it has actually run in an environment with the required toolchain and assets.

## Next audit steps

- Enumerate the contents of `src/data/trainers.h` and `src/data/trainer_parties.h`, including multi-trainer, rematch, Frontier and scripted battle paths; inspect alternate battle-team data.
- Trace the full new-game sequence and determine the safest point to replace the starter-only setup with six generated level-50 Pokémon. `NewGameInitData()` currently explicitly sets `gPlayerPartyCount = 0` after clearing party data.
- Enumerate the eight Gym maps, leaders, Elite Four and Champion, and inspect party structures and level fields.
- Trace map group/header/connection/warp definitions and select a compact set of connected city districts.
- Inspect existing build workflow and tool requirements; run a baseline build before gameplay changes when a build environment is available.
- Design progression flags and a concise event graph before replacing story scripts.

## Status

This audit has now confirmed the actual trainer party source files (`src/data/trainers.h` and `src/data/trainer_parties.h`) and the new-game party reset point in `src/new_game.c`. The eight Gym maps are separate JSON map definitions; for example, Rustboro and Dewford Gym maps bind their leader sprites to event scripts. A scan of trainer-party source shows 1,825 level fields spanning 3–78, so a correct level-50 pass must account for the full trainer-party catalog and alternate scripted teams. No gameplay, trainer, map, save, or battle code has been modified yet. Compilation and emulator tests have not yet been run.
