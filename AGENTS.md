# BPVR - Compact Layout (with some more slots and one more zone)

A Stellaris mod (game **4.6.x**): BPV Reborn's building slots laid out as 8 government
slots in 2 rows of 4 and one row of 4 in every other zone. Needs the core, `BPVR - More Building
Slots`, kept as a subscription (its district and zone overrides follow game patches); replaces
`BPVR - City 9 Slot`, `- 3 City Zones`, `- 4 Zone Slots` (folded in 2026-11-10, all numbers in
`common/scripted_variables/!!!bpvr_layout_settings.txt`) and `BPV Reborn - Zone Single Row Mode`; what, why and the playset: `README.md`. Workspace context: `../AGENTS.md`.

- **Public with the GUI author's permission**: the GUI files are modified copies of Sakura's
  Single Row Mode, and Sakura answered our request on the core mod's Workshop page (3576125834,
  2026-11-11 10:36 PST, to `MirkoMachine`): "please feel free to share your mod with us". Keep
  the credits in `README.md` and the store texts (`PUBLISHING.md`: store texts, IDs, checklist).
- Repo name and folder stay `stellaris-mod-BPVR-Layout` / `bpvr_layout/`; the public name lives
  in `descriptor.mod` only.
- Only `bpvr_layout/` gets linked into the game: `scripts/link-mod.sh
  stellaris-mod-BPVR-Layout/bpvr_layout` from the workspace root, launcher closed.
- Keep the GUI files byte-identical to Single Row Mode except lines marked `# BPVR-Layout`, so an
  upstream update is a three-way merge (`README.md`, "Updating from upstream").
  Expected error.log noise without Gigastructures: `Inexistent sprite type "GFX_*giga_birch*"`
  and `Gui type … is missing a name` from `zzzz_bpvr_giga_gui_birch_districts_uiod.gui`
  (Sakura's file, kept byte-identical; seen 2026-11-18). Cosmetic, not a finding.
  Likewise `Inexistent sprite type "GFX_sxx_button_district_*"` from `zzzz_sxx_districts_ui.gui`
  (the `sxx_*` districts' mod is not installed; seen 2026-11-25), and the same for `GFX_touhou_*` /
  `GFX_spth_*` from `zzzz_touhou_planet_ui.gui` (Touhou districts, upstream since 2026-12-01).
  CWTools (`scripts/cwtools_check.py`) reports a parse error at the `@[ … ]` inline maths in
  `zzzz_planet_view.gui` and the birch file: its parser's gap, the game reads them (2026-12-01).
  Its count is 1047 since the Touhou file came in with 1.0.1 (749 in `zzzz_sxx_districts_ui.gui`,
  296 in `zzzz_touhou_planet_ui.gui`, the two parse errors). The same on game 4.6.1 and 4.6.2
  (2026-12-04): GUI type lookups (fonts, sounds, sprites), inline maths in `size`/`position`, the
  Touhou mod's own loc keys. The 751 of 2026-11-27 predates the Touhou file.
- Slot counts are BPVR scripted variables (`@BPV_CITY_SLOT`, `@BPV_ZONE_SLOT`,
  `@BPV_CITY_ZONES`), first definition wins; the core's help files explain them
  (`steamapps/workshop/content/281990/3576125834/help/`).

## Single Row Mode update of 2026-12-09 (descriptor still 1.1.0): nothing to merge

`../stellaris-upstream`, `git diff --ignore-cr-at-eol` of the 2026-12-09 snapshot:
- `zzzz_sxx_districts_ui.gui` (CRLF → LF) and `zzzz_touhou_planet_ui.gui` (LF → CRLF) changed line
  endings only; `zzzz_planet_view.gui` and the birch file did not change. Ours match upstream up
  to the touhou file's line endings, which the game ignores. Not copied: that alone would be an
  edit under `bpvr_layout/`, so a version bump, for nothing.
- New: `interface/zzzz_bpvr_azur_district_backgrounds.gfx` and its two `.dds`
  (`gfx/interface/planetview/district_backgrounds/bpvr_azur_{city,secondary}_bg.dds`), background
  sprites `GFX_district_azur_*_bg` for a third-party mod's `azur` districts. Additive and cosmetic;
  only players of that mod miss them, since this mod replaces Single Row Mode. Not taken (open,
  the user's call): taking them means 1.0.3 and shipping Sakura's art next to the GUI files the
  permission already covers. Not installed here, so untestable.

## Gestalt housing (2026-12-05): branch `feature/gestalt-housing`, never released

Game 4.6.2 raises the housing `tech_housing_2` gives `district_hive` and `district_nexus` from
100 to 200; the core's `00_urban_districts_game.txt` redefines both with 100 (point 2 of our
Workshop comment, still open). The user, 2026-12-05: fix it for their own games on a branch, to
delete once the core is fixed; never released (they would not upload a mod with it).
- The branch (worktree `../worktrees/stellaris-mod-BPVR-Layout@feature-gestalt-housing`, linked
  with `slink` from there) adds `common/districts/zz_bpvr_layout_gestalt_housing.txt`: vanilla
  4.6.2's two blocks with the core's one change (`zone_slots` through `BPV_district_slots`), as
  the `zone_default` fix did. Diffed: against the core only the 200, against vanilla only the
  inline script line. `zz_` sorts after both, so ours wins (extraction `extractor/mods.py`
  `overlay`, core then ours: only our file still defines either key, both at 200). Its descriptor
  says `1.0.2-gestalt`, so the launcher tells it from the Workshop's 1.0.2.
- No additive way: no modifier key scales one district's housing (`modifiers.log` has
  `district_hive_*` only for max and build speed). A duplicate district key, like the core's own
  78; the crashing kind is buildings.
- CWTools on the branch: 1049 findings (1047 on `main`), both new ones vanilla's own
  `has_carrier_flag`, a 4.6 trigger the pre-4.6 rules lack.
- Seen in game (2026-12-05, 4.6.2 beta, the save `roamingcybergang_387306957/2259.05.27`, `play 33`,
  screenshots `screenshot_2026-12-05_14-07-37`/`-52`): Redoubt's `district_hive` gives +2100 housing
  per level (1200 base, 600 hive world, 100 Housing I, **200** Housing II; the core's copy: 2000),
  17 levels +35,700; the empire lacks `tr_prosperity_extended_hives`, the only other +100.
  `play 37`, Data Corrupted (shattered ring, `district_nexus` level 3, screenshots
  `screenshot_2026-12-05_14-12-02`/`-05`): +1400 per level (1100 base, 100 Housing I, **200**
  Housing II; core: 1300), 3 levels +4200. (Alpha Complex's "Nexus Segment" is
  `district_rw_nexus`, which 4.6.2 does not change.)
- `error.log` of that run: `Malformed token: @city_cost` at both districts' cost. `@city_cost` is
  defined at the top of vanilla's file, local to it, so a block copied into another file loses it
  (the districts probably cost nothing; the build tooltips show no minerals). The file now defines
  it (500, vanilla's). Neither the diffs nor CWTools caught it: grep a copied block for `@` and
  copy each variable's definition with it. Otherwise only the two expected "already exists" lines.
  The fix still owes a launch: `error.log` clean, the build tooltip shows 500 minerals.
- Work for `main` while it lives: commit on `main`, then `git merge main` in the worktree.
- Once the core has 200 (diff its `00_urban_districts_game.txt` in each `stellaris-upstream`
  snapshot): `slink stellaris-mod-BPVR-Layout/bpvr_layout` (launcher closed), remove the
  worktree, `git branch -D feature/gestalt-housing`, drop this section.

## Core update of 2026-12-05 (descriptor still 1.2.0): `zone_default` back on `@BPV_CITY_SLOT`

One line changed (`../stellaris-upstream`, `git diff --ignore-cr-at-eol` of the 2026-12-05
snapshot): `zone_default`'s `max_buildings` is `@BPV_CITY_SLOT` again, point 1 of our Workshop
comment. Its block is now identical to our override's (comments and whitespace aside), so
`common/zones/zz_bpvr_layout_zone_default.txt` is removed: the government zone gets 8 from the
core alone. The other zones stay on `@BPV_ZONE_SLOT` (4). The hive/nexus housing (point 2) is
unchanged: the core's districts file has not moved since 2026-12-02.
Checked in game the same day (4.6.2 open beta, the user's campaign): government zone 8 in two
rows, specialization zones 4, `error.log` clean (`PUBLISHING.md`, 1.0.2).

## Core update of 2026-12-04 (descriptor still 1.2.0): every zone on `@BPV_ZONE_SLOT`; `zone_default` superseded above

The core no longer uses `@BPV_CITY_SLOT` anywhere (`../stellaris-upstream`, `git diff
--ignore-cr-at-eol` of the 2026-12-04 snapshot). Every zone that had it, `zone_default` included,
now gets `@BPV_ZONE_SLOT`. The core's help file still says `@BPV_CITY_SLOT` sizes "the main city
zone". `zone_default` is that zone (vanilla 6). It had `@BPV_CITY_SLOT` from the first snapshot
(2026-11-27) up to 2026-12-03.
- With our 8 / 4, the government zone drops from 8 slots to **4**: one row of our two-row
  government layout. The arkship, habitat, resort and cosmogenesis zones get 4, and since they
  show as one row of 4, the 2026-12-03 overflow question below is moot.
- It looks like a find-and-replace that went one zone too far. Asked on the core's Workshop page
  (draft in `PUBLISHING.md`, 1.0.2).
- **Our fix (2026-12-04, the user: "properly fix it on our end"; removed 2026-12-05, above):**
  `common/zones/zz_bpvr_layout_zone_default.txt` redefines `zone_default` alone. It is vanilla
  4.6.2's block with `max_buildings = @BPV_CITY_SLOT`, which is all the core changes in that zone
  too, so none of the core's text is copied.
  - The definition in the file sorting last wins, as the core's own `_game` files rely on against
    vanilla: `zz_` beats `00_zones_game.txt`.
  - Extractor check (`--mod` core, then ours): `zone_default` 8, the resort zones 4.
  - It is a duplicate key, the same class as the core's own zone redefinitions (the buildings
    kind is the one that crashed).
  - Remove the file once the core sizes `zone_default` by `@BPV_CITY_SLOT` again. A game patch
    that changes `zone_default` (`keydiff.py`) means copying vanilla's block again.
  - A colony that already had more buildings in the zone keeps them (the user's arkship).
  - CWTools: 6 findings in that file (`included_buildings`, the nomadic cost inline script, the
    4.6 building sets), the pre-4.6 rules on vanilla's own block. The count is 1053 since.
- Game 4.6.2 (open beta of 2026-12-04) doubles `district_hive` / `district_nexus` housing
  (100 → 200). The core redefines both in `00_urban_districts_game.txt` with 4.6.1's 100, so
  everyone with the core loses that until it is updated. That is in the same Workshop comment.
  The core's other overrides match 4.6.2: its full-file buildings are unchanged in vanilla, its
  agreement terms are not among the two 4.6.2 changed, and vanilla's only zone change is a new
  zone (`zone_exotic_gases_volcanic`, the default slot count).

## Core update of 2026-12-03 (descriptor still 1.2.0): the scaled zones get the full count; superseded above

The core dropped the fractions of 2026-12-02: the arkship, habitat hydroponics / research,
resort and `zone_cosmogenesis_default` zones get `@BPV_CITY_SLOT` itself, `zone_machine_replication`
`@BPV_ZONE_SLOT` (`../stellaris-upstream`, `git diff --ignore-cr-at-eol` of the 2026-12-03
snapshot). With our 8 / 4 that is **8 slots** in each of those zones (core default: 6), 4 in
machine replication. Resort and habitat zones are city-district specialization zones, which this
mod shows as one row of 4 (`@secondary_zone_slot_h`, `buildings_box` 205 px tall, no
`max_slots_vertical`), and the city district has room for 3 zone rows only
(`@main_district_scroll_x`). So 8 slots wrap into a second row that overlaps the next zone or is
cut off — unchecked. Options if it breaks: accept it, a smaller `@BPV_CITY_SLOT` (moves the
government zone too), or ask Sakura for a separate variable for these zones. The arkship zones sit
in the arkship view; check them too. Machine replication's 4 fit the row.

## Core update of 2026-12-02 (descriptor still 1.2.0): 1.0.2, comments only; superseded above

- `@BPV_CITY_SLOT` no longer sizes the government zone alone: the core sizes the arkship zones
  and the habitat hydroponics / research zones `@[BPV_CITY_SLOT * 3 / 6]`, the resort zones and
  `zone_cosmogenesis_default` `@[BPV_CITY_SLOT * 1 / 6]`, `zone_machine_replication`
  `@[BPV_ZONE_SLOT * 1 / 3]` (vanilla 1 for the last three). Changing a slot number moves those
  zones too. With our 8 / 4: 4 per arkship and habitat zone, 8/6 and 4/3 for the others; how
  the game rounds that is the open check (`PUBLISHING.md`, 1.0.2).
- Its new `00_agreement_term_values_game.txt` and `06_arkship_levels_game.txt` redefine vanilla's
  keys under another file name (vanilla's lack `_game`), like its zones and districts: duplicate
  keys, but not buildings, the kind that has not crashed.

## Game 4.6 (2026-11-25): rebased onto the 4.6 upstreams; checked in game and uploaded 2026-11-26

**The BPVR core's update of 2026-11-25 crashed 4.6.0 while loading, at random (reported on its
Workshop page, 3576125834, 2026-11-26). Its workaround, core 1.2.0 (Workshop files 2026-11-26
15:43), fixes it: the core alone, 3 of 3 native launches clean on mkDell (2026-11-26, 15:56–16:00;
before, 3 of 3 crashed), no "already exists" line for a building in `error.log`, no crash folder.
With UIOD and our Layout (16:03, mkDell): loaded and generated a galaxy, `error.log` only the
known noise, and the user reports the Layout working in game. Uploaded to the Workshop the same day; Sakura told on the core's page.**
- Core 1.2.0 (2026-11-26, read on mkDell): the two files are renamed to vanilla's,
  `00_capital_buildings.txt` and `11_primitive_buildings.txt`, so they replace vanilla's files
  instead of redefining keys. Each holds all of vanilla 4.6.0's keys (20 and 28) and differs only
  by `branch_office_target_max_buildings_add = @BPV_CORP_SLOT_ADD_*` and comments. A full-file
  override must follow every patch that touches those files: diff them against the game after
  each update.
- Engine cause (Paradox forum bug report of 2026-10-18, 4.5.2, Windows build reverse-engineered,
  quoted by Sakura on 2026-11-26 — "Paradox should take responsibility"): redefining a vanilla
  building destroys the old one's modifier records but leaves their entries in the `modifier:`
  parser's global registry; a post-load loop then writes modifier ids into the freed objects (use
  after free). Linux's allocator puts live objects there and crashes, native and Proton alike;
  native Windows usually survives. Our guess sent to the author (links by key, `convert_to`) was
  wrong.
- Cause found (2026-11-26, the author's guess, confirmed by tally): the core's `common/buildings/`
  files, `00_capital_buildings_game.txt` and `11_primitive_buildings_game.txt`, define 14 vanilla
  buildings again under another file name (`error.log`: "Object with key: building_capital
  already exists, using the one at … `_game.txt`"). A local copy of the core without those two
  files: 6 of 6 launches clean (4 confirmed in the logs; with UIOD). The Workshop core the same
  day, same machine: 2 of 4 crashed. Its other 78 duplicate keys (districts, zones, starbase
  levels, agreement terms) stay in the copy and do not crash. Sent with the result: a guess,
  unverifiable (stripped binary), that other buildings link to the capitals by key
  (`convert_to` in `13_fallen_empire_buildings.txt` and `21_wilderness_buildings.txt`,
  `upgrades` in `16_first_contact_buildings.txt`) and a parallel load sometimes leaves a link to
  the discarded vanilla copy. Not a rename fix: the core's files hold 13 of the vanilla file's 20
  buildings and 1 of 28. The patch notes since 4.5.0 say only that duplicate keys now always log
  an error (4.5.1); nothing about them crashing.
- Testing a change to a Workshop mod: Steam restores a deleted or moved file of a subscribed item
  at the next launch, unnoticed (the files keep their old dates). Copy the item to a local folder,
  drop `remote_file_id` and rename it in `descriptor.mod`, `slink` it, and enable it instead of
  the Workshop item; check each run in `dlc_load.json` and `error.log` before the next launch
  (`logs/` is rewritten at each launch).
- Tally (2026-11-26, mkMac2014; also seen on 2 more machines): no mods 0 of 5 crashed, UIOD
  alone 0 of 5+, **the core alone 3 of 3** (also after unsubscribe/resubscribe), core + UIOD
  (± Single Row Mode, ± the add-ons City 12 Slot / 3 City Zones / 6 Zone Slots) 3 of 6.
  2026-11-25 (another machine): 10 of 12 with the core, 0 of 3 without.
- Signature: SIGSEGV about 15-25 s after the last `error.log` line (~126-150 lines, end of
  database loading), stack `+0x123eda7`/`+0x123edaa` → `+0xfdfdf9` → `+0x170b1f3` → `+0x9f6b6f`.
  A SIGABRT in a worker thread via `libsteam_api.so`, after 34 lines (`_20261126_101231`, UIOD
  alone), is another crash. The Windows build (Proton, `PROTON_USE_WINED3D=1`) crashes too:
  `EXCEPTION_ACCESS_VIOLATION` at `0x1403DCD03`, same stage.
- Not the cause: our Layout, Single Row Mode, UIOD, the load order, the slot add-ons, a corrupt
  download, the game files, kernel or driver.
- The core's files against vanilla 4.6, object by object with its variables at their defaults:
  vanilla apart from the variables, except the district `zone_slots`, whose `BPV_district_slots`
  inline script gives rural districts their urban slot twice (`slot_energy`,
  `slot_energy_urban`, `slot_energy_urban`; vanilla has the first two). Asked the author whether
  that is intended and new; we have no older core files to tell.
- Crash folders: native `stellaris_20261125_162053` to `_170214` (other machine),
  `stellaris_20261126_081421` to `_104048`; Proton `stellaris_20261126_110018` in the prefix.

Upstream updated on 2026-11-25 (Workshop files of that date): the BPVR core now writes 4.6's
`included_buildings` in its zone copies (the 4.6.0 break: `error.log` "Unexpected token:
include", zones without buildings), and Single Row Mode 1.1.0 and UIOD are `v4.6.*`.
- `zzzz_planet_view.gui` is Single Row Mode 1.1.0 plus our `# BPVR-Layout` lines (three-way
  merge, `README.md`). That brings 4.6's `ideology_window` and the pop job info block of UIOD 4.6
  (14 lines, `pop_factions` / `wanted_factions`), so our UIOD 4.5 copy of that block is gone.
- Single Row Mode now also ships `zzzz_sxx_districts_ui.gui`, the district windows of a
  third-party mod's `sxx_*` districts. Copied byte-identical, without our layout changes: not
  installed here, so untested.
- Turning this mod off in a running campaign drops its slot settings (8 government slots, third
  city zone, 4 per zone); untested what happens to buildings in them.

## Status (2026-11-10): 0.2.2 checked in game with only the BPVR core next to it (screenshot `2026_11_10_12`): 8 government slots, 3 zones of 4, rural zones 2×2 — the folded add-ons work — and Colony Production on 3 lines beside the city district. 0.2.1 checked in game: no city district scrollbar, nothing cut off (screenshot `2026_11_10_11`).
The layout (0.1.3 or 0.2.0) checked on an arkship, a volcanic capital, an orbital habitat and a shattered ring segment
(screenshots `2026_11_10_7`–`_10`): same layout on each, one main district, up to 27 cubes fit. 0.1.3 checked in game: Colony Production beside the city district, Build Queue moved up (screenshot `2026_11_10_6`). 0.1.2 checked in game — 8 government slots as 2×4, district cubes under them, specialization zones 1×4, rural zones 2×2, nothing overlapping (screenshot `2026_11_10_5`; 0.1.0: `_1`, UIOD and the BPVR modes for comparison: `_2`–`_4`)
