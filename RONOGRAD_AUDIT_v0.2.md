# Ronograd mod — audit vs base assets (v0.2)

Sources audited: `games.zip` (donbass2014 = generic/Makedonski 0.1 template, ukraine2022 = separate full ruleset) and your Claude-coded `ronograd-mod (7).zip` (13 cities, 250×250 grid).

## Lineage
Ronograd is a re-themed clone of **Donbass 2014**, not Ukraine 2022: same `engine`, `rules:"generic"`, `format:2` sim-rules, `scen` shape, `files.json` manifest convention. Claude correctly stripped the Donbass politics layer (events/decisions/neutral/truce/patron/pocket/border/spawn all emptied or module-off) and built a clean small scenario: TF at the FOB vs OPFOR on the island, 2 bridges with correct zone chains, city pop/VP kept consistent between `sim-grid.json`, `sim-rules.json:cities` and `blocks.result` (all 13 match — verified).

## Bugs / unfinished donor leftovers found
1. **Economy never rescaled.** `conflict.sides[].econ`, `unitCap`, `mob` were byte-identical to Donbass, tuned for 8,054k pop. Ronograd total pop is **108k** (TF holds 0.3k at start). TF manpower income from population was effectively zero; unit-cap `perPop:250` was meaningless at this scale.
2. **VP scoring disabled while configured.** `result` was in `modulesOff` (game + scen) despite `blocks.result` (day-120 VP, 82 VP pool, win threshold 49) and `cities.vpOnly:"result.vpCities"` being set up. No endgame scoring would run.
3. **Dead elite unit.** OPFOR `korpus` elite gated on `dec.army_corps` — a Donbass decision. With `decisions:[]` it could never unlock.
4. **Mobilization empty.** `mob.sides[].steps = [[],[]]`, plus donor gates (`cities:4`, `popCap:300`) oversized for 13 cities / 108k pop.
5. **Donbass display leftovers (visible in-game):** auto-name format/abbreviations in Russian (`fmt`, `names[].abbr`), elite/template names `dobro/ngu` (Добробат/НГУ) with a Ukrainian battalion name pool (Kryvbas, Shakhtarsk, Artemivsk…).
6. **Starting forces:** both TF brigades stacked on the identical cell (61.2,127.7); neither side had artillery.
7. **Mod manifest placeholder:** `ronograd.json` author `"me"`, empty `texts.en`, no README/install notes.
8. **Donor text bloat (kept, deliberate):** `game.json:texts` still carries ~277 Donbass keys per language (`ev.*`, `dec.ua_*`, `city.donetsk`, …). Inert with events/decisions empty; pruning risks missing-key UI breakage without in-engine testing.

## Patched in v0.2 (`/artifacts/ronograd-mod-v0.2.zip`, also extracted in repo at `ronograd/`)
- `result` module on (game + scen) — day-120 VP endgame now runs alongside the 14-day hold-the-capitals decisive wins.
- Economy rescaled: TF draft 6→18, popMp 0.15→1.5; OPFOR draft 1→4, popMp 1.25→0.35; `unitCap.perPop` 250→5. All in one place (`conflict.sides[].econ`, tune keys `POP_MP_*`/`DRAFT_*` unchanged) — these are scaling estimates (exact pop→MP formula lives in the engine), tune after a playtest.
- `korpus` elite opens at start. Mobilization waves added (TF d30/d75, OPFOR d25/d70, donor step shape); `mob.cities` 4→1, `popCap` 300→15.
- English auto-names (`{abbr} {n}`, Inf. Bde/Militia/…); elites/tpls relabelled TF Volunteers / TF Rifles / Corps / Combined Group; volunteer battalion name pool re-themed to Ronograd places.
- TF brigades un-stacked; +1 artillery battalion per capital. `city.<key>` labels added for the 13 Ronograd places. Manifest filled in (author, about text, version 0.2). `sim-grid.json`, `map-lines.json`, `files.json` byte-identical to your draft.

## Validation
Node cross-reference checker (133 checks, all pass): every city key referenced by scen/rules/victory/VP exists in the grid; pop/VP match grid↔rules; force/mob types exist in unit kinds; elite labels/open-gates resolve; bridge zone chains tile cellA+1…cellB−1; modules consistent; no Donbass city keys leak into rules/scen.

## Open risks needing an in-engine check (can't verify from assets alone)
1. **Missing `.bin` rendering assets.** Donbass ships `map.bin/elev1k.bin/elevview.bin/roads.bin/rails.bin/countries.bin/skyregions.bin`; Ronograd ships JSON only and relies on `sim-grid.json`'s embedded grids. If the map renders blank/flat, an exporter for those bins is the missing piece.
2. **`files.json` stamp** cannot be recomputed from the assets (tried sha1-of-concat / hash-list variants against both Donbass and Ronograd stamps). Left untouched; regenerate with Claude's toolchain if the loader verifies it.
3. **Balance numbers** (economy, wave sizes/days) are first-pass scaling from Donbass ratios — treat v0.2 as a playable-correct baseline, then tune in-engine.
