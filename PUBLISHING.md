# Publishing

Store copy and checklist for **BPVR - Compact Layout (with some more slots and one more zone)**.
**Steam Workshop only**: the Paradox Mods upload failed (below) and was given up on 2026-11-11;
its text stays here for a later try. Both stores are uploaded through the **Paradox Launcher** (Mod Tools → Upload Mod). Only
`bpvr_layout/` ships. `assets/` holds the thumbnail source (`thumbnail.svg`, our own art, rendered
with `rsvg-convert -w 512 -h 512 assets/thumbnail.svg -o bpvr_layout/thumbnail.png`) and the
store screenshot `planet-view.png`, cropped from the user's own F12 shot `2026_11_10_12.png` (the
0.2.2 check) to the planet window (`magick <shot> -crop 1220x1086+56+304 +repage <out>`).

Permission: Sakura (author of the GUI files' original, BPV Reborn - Zone Single Row Mode),
2026-11-11, on the core mod's Workshop page — `AGENTS.md`.

## 1.0.2 (2026-12-02): BPVR core update

**2026-12-05: the core put `zone_default` back on `@BPV_CITY_SLOT`** (`AGENTS.md`, "Core update of
2026-12-05"), so the override below is gone again: 1.0.2 no longer touches the zones. The other
zones stay at 4.
- [x] In game (2026-12-05, game 4.6.2 open beta, the user's campaign, dev copy only next to the
      core of 2026-12-05; screenshot `screenshot_2026-12-05_13-13-20`): the capital arkship's
      government zone has 8 slots in two rows of 4, three specialization zones of one row of 4,
      the arkship zones 4 (2×2). `error.log`: one `zone_default` "already exists" (the core over
      vanilla), the three expected "Variable name BPV_* is already taken", nothing naming
      `zzzz_planet_view.gui`.
- Change note for the upload: "Follows the BPVR core's updates of 2026-12-02 to 2026-12-05: the
  main city zone has the city slot setting (8), the zones the core now sizes with the zone slot
  setting get 4, one row each. Tested on Stellaris 4.6.2 (open beta)."
- [x] Comment on the core's Workshop page (below, 2026-12-04): posted 2026-12-04.
- [x] Follow-up comment (point 1 fixed on 2026-12-05, point 2 still open), posted 2026-12-05:

```
Thanks for the quick fix, Sakura! zone_default is back on @BPV_CITY_SLOT, and I've removed the workaround from my layout mod.

The hive/nexus housing point still stands: 00_urban_districts_game.txt still gives district_hive and district_nexus planet_housing_add = 100, while Stellaris 4.6.2 (currently in open beta, release planned for 2026-12-10) raises both to 200. Once 4.6.2 is out, hive and machine worlds will keep the old housing for everyone with the core loaded.
```

**2026-12-04: the core changed a third time; superseded above** (`AGENTS.md`, "Core update of 2026-12-04"): every
zone, the government zone included, now has `@BPV_ZONE_SLOT` (4 with ours). This mod puts the
government zone back on `@BPV_CITY_SLOT` (`common/zones/zz_bpvr_layout_zone_default.txt`,
`AGENTS.md`).
- [ ] In game (game restarted): a new colony's government zone has 8 slots in two rows of 4; the
      resort, habitat and arkship zones have 4 (one row); `error.log` has no new line for
      `zone_default` beyond the "already exists" the core's own overrides cause.
- Change note for the upload: "The BPVR core's update of 2026-12-04 sizes the main city zone
  with the zone slot setting; this mod gives it the city slot setting (8) again. The other zones
  the core now sizes with the zone slot setting get 4, one row each. Tested on Stellaris 4.6.2."
- [ ] Comment on the core's Workshop page
      (https://steamcommunity.com/sharedfiles/filedetails/?id=3576125834):

```
Hi Sakura, thanks for the quick updates! Two things about today's update (2026-12-04):

[b]1. zone_default now uses @BPV_ZONE_SLOT.[/b] In common/zones/00_zones_game.txt, zone_default (the main city zone) went from max_buildings = @BPV_CITY_SLOT to @BPV_ZONE_SLOT, and @BPV_CITY_SLOT is no longer used anywhere. The help file still says @BPV_CITY_SLOT sets the main city zone, so players who changed it no longer get their city slots. Intended, or did the replacement catch one zone too many?

[b]2. Stellaris 4.6.2 (open beta, release planned for 2026-12-10)[/b] doubles the housing of district_hive and district_nexus (planet_housing_add 100 → 200). 00_urban_districts_game.txt redefines both with 100, so hive and machine worlds keep the old housing while the core is loaded.
```

The core changed again on 2026-12-03: the zones below get the full `@BPV_CITY_SLOT` /
`@BPV_ZONE_SLOT` instead of the fractions (8 and 4 with ours). The rest of this section was
written for 2026-12-02.

The BPVR core's update of 2026-12-02 (descriptor still 1.2.0) scales the arkship, habitat
hydroponics / research, resort and `zone_cosmogenesis_default` zones from `@BPV_CITY_SLOT`
(`zone_machine_replication` from `@BPV_ZONE_SLOT`). With our 8 and 4 that gives 4 per arkship and
habitat zone (as before) and 8/6 or 4/3 where vanilla has 1. Only the settings file's comments
changed.
- [x] `version="1.0.2"` (own `chore:` commit).
- [x] `slink stellaris-mod-BPVR-Layout/bpvr_layout` (launcher closed; it shows 1.0.2).
- [ ] In game, with the core of 2026-12-03 (it changed again: the zones above get the full
      `@BPV_CITY_SLOT`, 8 with ours, `AGENTS.md`): a resort world's zones and a habitat
      hydroponics zone (8 slots: do they wrap into a second row, and does it overlap the next
      zone?), an arkship zone (8), a machine world's replication zone (4).
- [x] Uploaded 2026-12-05 with the change note at the top of this section; Workshop public, updated
      12:36 UTC, description as generated. Was: `scripts/store_texts.py --all` (launcher closed), `scripts/clean-mods.sh`, upload to the
      Workshop. Change note: superseded by the 2026-12-04 one at the top of this section (was: "Follows the BPVR core's updates of 2026-12-02 and 2026-12-03 (comments only).
      Tested on Stellaris 4.6.1."; then diff the Workshop description against
      `store_texts.py`'s output (the launcher keeps the old one).

## 1.0.1 (2026-12-01): Single Row Mode update

Merged Single Row Mode's update of 2026-12-01 (descriptor still 1.1.0): the colony summary's side
window lets clicks through (`alwaysTransparent`), and its new Touhou districts GUI file is copied as
is. Game 4.6.1 is live; the BPVR core (1.2.0) has not changed since 2026-11-26.
- [x] `version="1.0.1"` (own `chore:` commit).
- [x] `slink stellaris-mod-BPVR-Layout/bpvr_layout` (launcher closed).
- [x] In game on 4.6.1, with UIOD (updated 2026-11-30) and the core: planet view of a capital,
      clicks on the colony summary column, `error.log` only the known noise (2026-12-01, the
      user's full playset: everything in and near the summary reacts; no line names
      `zzzz_planet_view.gui`; the building "already exists" lines come from another mod, this
      one ships no buildings).
- [x] `scripts/store_texts.py --all` (launcher closed), `scripts/clean-mods.sh`, upload to the
      Workshop. Change note: "Merged the latest BPV Reborn - Zone Single Row Mode (colony summary
      no longer blocks clicks, Touhou districts support). Tested on Stellaris 4.6.1."
      Uploaded 2026-12-01 19:18. The upload left the Workshop description at its first one
      ("Built for Stellaris 4.5.x", the 4.6 upload had not changed it either), and the launcher's
      form held that text afterwards: pasted by hand on the Workshop page, then checked against
      the store API (identical).

## Update for game 4.6 (2026-11-25)

Rebased onto Single Row Mode 1.1.0, the BPVR core's 4.6 update and UIOD 4.6 (`AGENTS.md`,
"Game 4.6"). Needs UIOD 4.6, so 4.6 only.
- [x] `supported_version="v4.6.*"`; store text says 4.6.x.
- [ ] `version="1.1.0"` (own `chore:` commit).
- [ ] In game, with UIOD and the BPVR core (both updated): README test plan 1–3, the planet
      view's ideology flags, the pop job info box (factions lines) and no scrollbar in the city
      district.
- [ ] `scripts/store_texts.py --all` (launcher closed), `scripts/clean-mods.sh`, upload to the
      Workshop. Change note: "Supports Stellaris 4.6 (Willpower): rebased onto BPV Reborn - Zone
      Single Row Mode 1.1.0 and UI Overhaul Dynamic 4.6."

## Checklist (first release, 1.0.0)

- [x] Layout checked in game on 0.2.2 with only UIOD and the BPVR core next to it (`AGENTS.md`,
      Status), on a capital, an arkship, a habitat and a ring segment.
- [x] `picture="thumbnail.png"` (512×512, our own art), tags, public name.
- [x] `version="1.0.0"` (own `chore:` commit).
- [x] GitHub repo `mkoester/stellaris-mod-BPVR-Layout` created public, pushed.
- [x] Discord forum `bpvr-compact-layout` under MODS, invite `jw6YtHsSej` (2026-11-11), in the
      store texts below, `README.md` and `../docs/discord.md`.
- [x] `scripts/clean-mods.sh` from the workspace root; `ls -A bpvr_layout` lists only
      `common/ descriptor.mod interface/ thumbnail.png`.
- [x] Launcher closed → `scripts/link-mod.sh stellaris-mod-BPVR-Layout/bpvr_layout` → launcher
      open. On Linux the upload dialog may not see a **symlinked** mod: then copy the folder into
      `<user dir>/mod/` and upload the copy.
- [x] Upload to **Steam Workshop** (2026-11-11) (description: BBCode below, then the "More from me" block from
      `../docs/store-more-from-me.md` without this mod's line). On the item's page: add
      `assets/planet-view.png`, and **Required items** → UI Overhaul Dynamic (`1623423360`) and
      BPVR - More Building Slots (`3576125834`). A first upload starts **Hidden**: set it Public.
      The launcher writes `remote_file_id` into `descriptor.mod`: commit it.
- [ ] ~~Upload to **Paradox Mods**~~ — given up (failed three times on 2026-11-11, the third with `2x2`, "check mod files and credentials";
      launcher log: `Finalizing publication failed`, logged in, identical payloads. New against
      Empty Hulls: the 62-character name, untried; whether UIOD and the BPVR core are on Paradox Mods
      at all is unchecked) (the launcher's form is filled by `slink`; check the saved page). Add
      the screenshot there too.
- [x] IDs into the table below, `../AGENTS.md` and `../docs/store-more-from-me.md`; then
      re-paste the "More from me" block into the other mods' descriptions, both stores
      (still to do: the Workshop blocks gained this mod's line).
- [ ] Unregister the dev copy (`slink --unlink stellaris-mod-BPVR-Layout/bpvr_layout`), subscribe
      to the Workshop item, and check the planet view once more in game.
- [ ] Optional: tell Sakura on the core mod's page, with the link.

## Published IDs

| Store | Item ID | URL |
|---|---|---|
| Steam Workshop | `3838089096` | https://steamcommunity.com/sharedfiles/filedetails/?id=3838089096 |
| Paradox Mods | — | not published |

`descriptor.mod` carries only the Workshop ID (`remote_file_id`); the launcher keeps the Paradox
one in its own database.

---

## Store description

`store/bpvr_layout.bbcode` is the Steam Workshop text (BBCode). `scripts/store_texts.py` in the workspace (run by `slink`, or on its own with the launcher closed) writes it into the launcher's upload form, with the "More from me" block appended, and makes the Paradox Mods HTML and short description from it. Edit the file, never the form.
