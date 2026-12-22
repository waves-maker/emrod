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


## Implemented on reconstruction/apocalypse-city

- `src/data/trainer_parties.h`: all 1,825 `.lvl` entries are set to 50.
- `src/new_game.c`: after warping into the truck map, a new save creates six unique level-50 Pokémon from the 386 standard Kanto/Johto/Hoenn species. Obsolete Unown placeholders, Egg and None are excluded. The native `CreateMon` path initializes the Pokémon records; seen/caught Pokédex flags are set.
- Gym leader introduction and defeat dialogue has been rewritten for all eight Hoenn Gyms to establish each leader's role in the post-Rupture city. The opening truck and Littleroot dialogue now frame the arrival as entry into an emergency shelter; the Route 101 rescue is a perimeter breach investigation. The city signs for all eight Gym districts and Ever Grande identify their emergency functions; Rustboro's Devon Corporation NPC dialogue introduces the Stone Archive district and emergency infrastructure.
- The eight original Gym maps, their trainerbattle commands, badge reward scripts and warp events are retained. The city/route graph is still the original Hoenn graph; no claim is made that the districts have been physically merged or that all story gates have been reworked.

## Validation status

- Static source checks: verified 1,825 trainer level fields; verified the party-generation species range excludes Egg/None and obsolete Unown IDs; verified the eight Gym leader dialogue labels remain present and terminated.
- Build: not run. The GitHub Actions workflow has produced no workflow runs/check-runs for the draft PR, and this environment cannot resolve `github.com` for a local clone.
- Emulator/progression/save tests: not run. Do not treat the current branch as a finished or validated ROM.


## Progression pass — opening and League

- The Route 101 rescue no longer calls the original `ChooseStarter` special. The six level-50 Pokémon from new-game initialization remain the player's only starting party.
- After the rescue, `VAR_BIRCH_LAB_STATE` is set to 4. The existing lab on-frame event then runs the Pokédex briefing and marks the adventure started, preserving the original save flags and the Oldale west-gate unlock.
- Birch's lab briefing now establishes the eight-sector investigation and issues the Pokédex as a field-research tool.
- Littleroot, Route 101 and Oldale tutorial text has been changed from the old “no Pokémon / catch Pokémon” tutorial to the shelter, perimeter breach and supply checkpoint narrative.
- The League door now explicitly checks all eight flags `FLAG_BADGE01_GET` through `FLAG_BADGE08_GET`, rather than relying on only badge 6. The eight Gym scripts were verified to set their corresponding badge flags.
- The existing Hoenn map graph and warps are intentionally retained in this pass. This keeps the original map assets and access scripts coherent while the story layer turns the towns into districts. It is not yet a physically merged city map or a fully rebuilt route topology.

## Static validation after progression pass

- Rescue event: no `ChooseStarter` call; sets `VAR_BIRCH_LAB_STATE, 4`; returns to Birch's lab.
- League gate: all eight badge flags are checked.
- Gym rewards: each of the eight Gym maps sets its corresponding badge flag.
- Rewritten script string directives: scanned across the edited opening, Gym, district-sign and League script files; no unterminated `.string` lines remain.
- Build, ROM playthrough and save/load testing remain unperformed.


## Battle Frontier level normalization — follow-up

- `src/battle_tower.c`: generated Battle Frontier opponent levels now resolve to `FRONTIER_MAX_LEVEL_50` for both the original Level 50 and Open Level modes. This covers the standard generated facility teams and the Frontier Brain paths that use the shared level resolver.
- Battle Tent facility selection still loads its own trainer/mon tables, but its opponent-level resolver now also returns `FRONTIER_MAX_LEVEL_50` instead of scaling to the player's highest Pokémon.
- Trainer Hill opponents now use `FRONTIER_MAX_LEVEL_50` instead of copying the player's highest party level.
- This change intentionally affects opponent generation only; it does not rewrite player Pokémon or save-block structures.
- Remaining special cases still require a dedicated audit: imported e-Reader / record-mixed trainer parties, stored apprentice parties, scripted/link battles that bypass the shared facility-level resolver. Trainer Hill's embedded species/moveset data remains intact; its generated opponent level is fixed at 50. No claim is made that every optional battle format has been normalized.
- No build or emulator test is available yet; validation for this pass is source-level only.
