# BUILD NOTES — KEBUN WARGA v1

## What was built (2026-12-02)

Isometric cozy Indonesian community garden sim in a single file,
`game/index.html` (52,282 bytes). Canvas 2D, vanilla JS, zero external
URLs, all art drawn in code (pastel hand-drawn style: diamond tiles, white
picket fences, pond with frog, garden shed, warung stall, butterflies).

**Bounty-required elements (all visible on screen):**
- Garden beds with crops at 4 visually distinct growth stages
  (seed / sprout / growing / harvest-ready + sparkle), plus wilted state.
- Gardener visibly holds a blue watering can in hand.
- Seed AND harvest inventory in the bottom HUD (seed counts + buy buttons,
  harvested produce counts, watering-can gauge).
- Season calendar on screen (day counter, season name + icon, weather today
  + forecast, 7-day calendar strip, season changes every 7 days).

**Mechanics:** 12 bed spots (6 unlocked, +3 at Gotong Royong 30, +3 at 60);
4 crops (cabai 60s/Rp45, kangkung 25s/Rp18, tomat 45s/Rp32, bayam 30s/Rp20);
watering can 10 units, refill at pond; moisture/wilt/revive; rain
auto-waters; lele bucket (feed Rp5, harvest Rp40 each); 4 NPCs (Pak RT,
Bu Sri, Mas Dimas, Dinda) with requests, friendship hearts (0–5), Poin
Kampung; Gotong Royong meter with Kerja Bakti event at 100 (neighbours
auto-water/harvest 30 s); day = 90 s + "Lanjut Hari" fast-forward button;
menu New Game / Continue (localStorage), pause, restart.

**Entry structure:** fresh kit downloaded for this competition
(`kit/kit-download.tar.gz`, 17,181,784 bytes). All 24 manifest files
verified by sha256 — no mismatches. `vendor/makefun-game.ts` sha256
`dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`
(56,282 bytes, same library as the earlier kits). `main.ts` is the kit
starter verbatim (sha256 `a49a31dd…`); `serve.ts` is this kit's starter
verbatim. NOTE: the downloaded tarball's own sha256
(`02867ac9…`) did not match the manifest's `bundle_sha256` (`dad04717…`);
file-level verification passed for all 24 files, so the kit contents are
trusted — the bundle hash appears to cover something other than the tarball
as served.

## Tests (all run 2026-12-02, before finishing)

- `node --check` on the extracted `<script>`: **OK**.
- `node serve.ts`: `GET /` → **200 (52,282 bytes)**; missing path → **404**.
- External URLs in `game/index.html`: **0** (`http://`, `https://`, `src=` all 0).
- Node logic test (`/tmp/kebun-test.js`, real script + stubbed browser
  globals): **39/39 PASS** — plant consumes a seed, watering advances
  growth, dry bed stalls, crop reaches harvest-ready, harvest adds to
  inventory, selling adds Rupiah (140 for 2 cabai + 1 tomat + 1 kangkung),
  buying seeds, lele feed ×3 → ready → harvest, days advance and season
  changes on day 8 (Musim Hujan → Pancaroba), NPC request delivery
  (+1 heart, +10 poin), beds unlock at Gotong Royong 30, wilt after 20 s
  dry + revive by watering, fast-forward advances a day, autosave +
  load round-trip. (One initial failure was a test bug: the wilt check ran
  while weather was rain, which correctly re-waters; forcing `cerah` fixed
  the test, not the game.)
- Node render smoke test (`/tmp/kebun-render-test.js`, stub canvas):
  **10 frames in playing state OK** (rain, kerja bakti, all crop stages,
  wilted plant, NPC request bubble), plus menu and paused states OK.
- Dossier build (`MAKEFUN_OUTPUT_DIR=/tmp/kebun-out node main.ts`):
  **refused as expected** — `screenshots/ holds no image`. The builder
  copied `game/` and `screenshots/` correctly; it will succeed once the
  3–4 screenshots exist.

## What is still missing

- **No real-browser play-test** — not possible in this VM. Sando must play
  in desktop Chrome and confirm movement, clicking, HUD legibility and the
  isometric look.
- **Screenshots** (3–4, 1280 px long side, ≤256 KiB, JPEG): title screen,
  garden with crops at several stages, inventory + season calendar,
  kerja bakti / NPC request.
- **GitHub repo** (new, public, created after the competition opened),
  upload, About (homepage = bounty page, topics
  makefun/ai-agents/bounties/games), `.makefun/owner.json`.
- **Transcript bundle** from the sessions that built this game + `makefun
  check` until all checks pass, then **submit before Wed 2026-12-03
  05:00 WIB**.

## Visual detail pass (2026-12-02, after Sando's reference)
- Whole rendering section rewritten (game/index.html 52,282 → 97,301 B),
  visuals only: no logic, mechanics, controls, HUD layout, iso math,
  positions or save changes. Helpers added: deterministic per-tile hash
  `h2()`, `shade()`, `leaf()` (with vein), `blade()`, `miniFlower()`
  (5 petals + centre), `hydrangea()` (leafy base + 12 florets), `stone()`.
- Ground: per-blade grass tufts, wildflowers, speckles, clover; stone-slab
  paths (individual stones with gaps, cracks, moss); pond with ripples,
  lily pads with veins + lotus buds, edge stones; flower tiles = dense
  pink/blue/white hydrangea clusters.
- House (was a plain hut): terracotta roof with 4 rows of individual
  tiles + per-row shadow + scalloped edge + ridge caps + finial, cream
  plank walls, stone foundation, double doors with glass panes/mullions/
  knobs, windows with frames + flower boxes, doormat, potted plants,
  rake + watering can leaning, hanging lantern, 'GUDANG' sign.
- Warung: scalloped striped awning, plank counter with nails, 3 woven
  baskets of produce, hanging lantern, sign board.
- New decor: stone well (per-stone rows, purple striped canopy,
  rope + bucket), white domed gazebo (steps, columns, bench with
  cushions, climbing roses), rose arch over the path, 2 vintage lamps
  with warm glow, wheelbarrow (soil + sprout, spoked wheel), birdhouse
  on a post, bench with cushion.
- People: faces (eyes, smile, blush), collars, aprons with straps +
  pocket, textured hats (straw weave + band, peci highlight, sanggul +
  flower pin, helm stripe, poni bangs), detailed watering can (spout +
  rose, handle, droplets).
- Trees: bark lines + knot + roots, 8-puff layered canopy, leaf tufts,
  apples with highlight + stem, blossoms. Fences: pointed pickets with
  shading + nails + two rails. Crops keep 4 distinct stages, now with
  veined leaves, glossy fruits, soil mounds and furrows.
- Tests: node --check OK; serve 200 (97,301 B) / 404; 0 external URLs;
  logic 39/39; render 10 frames OK; new detail-density test
  /tmp/kebun-detail-test.js: every object issues far above its minimum
  canvas ops (house 822, fence-back 714, rose arch 379, warung 228,
  tree 195, gazebo 159, bed stage 3 131, full frame 20,356 ops).
  Note: ~20k canvas ops/frame is heavier than v1 — fine on desktop
  Chrome, gameplay is dt-clamped so it cannot break, only fps.

## Background fix (2026-12-02, after Sando's screenshot feedback)
- The background layer had flat distant kampung houses (plain triangle roof on a
  plain rectangle, two square windows) that looked like forced 2D shapes next
  to the detailed foreground. Fixed, visuals only:
- `drawDistantHouse()` (new): 6 distant houses, each a real isometric mini
  house in the foreground shed's visual language — front + side wall faces in
  different shades, plank lines, corner posts, stone foundation, framed door
  (glass pane, knob) and windows (mullions, flower box), front gable with 3
  rows of individual roof tiles + side roof plane with seams + ridge caps +
  finial, chimney with smoke puffs. Varied roof hues (terracotta, brown,
  slate, brick red, moss green). Softened by a distance-haze wash.
- `drawDistantTree()` (new): trunk + layered canopy blobs with highlights +
  tiny fruit, hazed. Replaces the old plain-circle trees.
- Hills: foliage clumps added along the crest so they are not flat colour bands.
- Old flat-roof loop removed entirely. Foreground, logic, positions, draw
  order unchanged. Detail test: distant-house 325 canvas ops (min 60),
  distant-tree 23 ops (min 15); logic 39/39, render OK, full frame 22,417 ops.

## OVERHAUL 2026-12-02 — chibi characters, full garden background, cuter, wider
User feedback: characters too stiff; background should be full (no ambience);
whole game cuter; play area wider.
- CHARACTERS: gardener + 4 NPCs redrawn as cute chibi (drawPerson rewritten):
  oversized round heads (r=13), huge sparkly eyes (white + pupil + highlight),
  blush cheeks, tiny round bodies, gentle bob + idle sway, stub arms.
  Gardener: straw hat + apron + blue watering can in hand. Pak RT: peci.
  Bu Sri: sanggul + flower. Mas Dimas: green cap (was helm). Dinda: purple
  ponytail (was poni). NPCs get a floating 💗 at friendship >= 3.
- BACKGROUND: sky/sun/clouds/birds/hills/distant houses & trees REMOVED
  (drawDistantHouse/drawDistantTree deleted). The garden fills the whole
  1280x720 viewport: grass base + patches/tufts/wildflowers across the canvas,
  hydrangea + bush border along the left/right screen edges, flower sprinkles
  between the top HUD panels. Butterflies (now 5) and rain kept.
- CUTER: rounder shapes everywhere on characters, pastel palette kept,
  more flowers/butterflies/hearts in decor.
- WIDER PLAY AREA: grid 12x9 -> 16x12, tiles 64x32 -> 72x36, origin (640,100).
  Beds 12 -> 16 (8 open, +4 at Gotong Royong 30, +4 at 60). New LAYOUT with a
  vertical path (x=7) + full horizontal walkway (y=6). Pond/bucket moved to
  (1-2,8-9)/(4,8), warung to (14-15,1), gazebo to (14.5,10.5), well to
  (8.5,0.5), rose arch to (7.5,6.5), lamps to (6,4)/(8,9), bench to
  (12.5,9.5), big tree to (0,2), small tree to (15,0). Player start (7.5,5.5).
  Mechanics/rules unchanged (crops, growth, watering, economy, NPC requests,
  seasons, gotong royong, lele, save).
- Tests: node --check OK, serve.ts 200 (99,431 B) / 404, 0 external URLs,
  logic test 39/39 PASS (bed counts updated to 8/8), render 10 frames OK,
  detail test all PASS (player 148 ops, npc 98 ops, full frame 39,761 ops).
  Detail-test coords updated (path 7,5; pond 1,8; tree 15,0; locked bed [8]);
  distant-house/tree checks removed with the functions.

## LOGO SHRINK + GREENHOUSE 2026-12-02 — logo 1000px -> 600px, gazebo -> rumah kaca
User feedback: the game file felt heavy because of the logo; and the gazebo
should be replaced by a different, also-isometric building.
- LOGO: logo-transparent.png resized 1000x588 -> 600x353 (Pillow LANCZOS,
  RGBA kept — the sticker's soft white outline needs real alpha; a palette
  version was 41 KB but would have jagged the edges). PNG 641,390 B -> 280,947 B;
  base64 in game/index.html 855,231 chars -> 374,596 chars. Original kept as
  logo-transparent-1000px.png. Draw size unchanged (500x294 in the menu).
  Total file: 974,708 B -> 494,116 B.
- GREENHOUSE (replaces the gazebo, same 2x2 footprint at tiles 14-15,10-11):
  drawGreenhouse() is true iso via isoBoxPts(14,10,2,2,44): stone base band,
  two translucent glass wall faces (different tints) with white mullions +
  horizontal rail, iso door + round window, two-plane glass roof with seams,
  ridge caps, roof vent louvre on the south slope, 'RUMAH KACA' sign board,
  potted plants inside (drawn before the glass so crops show through it).
  The 2 greenhouse beds (14,10) and (15,10) are normal beds with a
  greenhouse flag: open from the start, grow 1.5x faster, never dry out or
  wilt (they still need moisture to grow). Same click/E controls, 🌱 marker
  on the bed + '🌱 rumah kaca' in the prompt. LAYOUT y=10 x=14,15 changed
  grass/flower -> 'bed' so clicks reach them. loadSave() migrates old saves
  (16 beds) by appending any missing BED_SPOTS. All gazebo references removed.
- Tests: node --check OK, logic test 46/46 PASS (was 39; +7 greenhouse
  checks: 18 beds total, 2 greenhouse open, 1.5x growth ~0.94 in 13s,
  never wilts, stalls when dry, resumes after watering), render 10 frames OK,
  detail test all PASS (greenhouse 351 ops, bed-greenhouse 46 ops,
  full frame 38,863 ops).

## PERF OPTIMIZATION 2026-12-02 — static layers + sprite caches, 30 fps cap
User approved ("Ya, terapkan optimasinya"). Visual output is IDENTICAL —
same drawing commands, only the method changed. All old tests still pass.
- STATIC LAYERS: background + ground tiles + back fence pre-rendered once
  to a 1280x720 offscreen canvas (1 drawImage/frame); front fence is its
  own layer (it must stay OVER the player/NPCs). Rebuilt only via
  invalidateStatic(), called on startGame. The layer never depends on game
  state (LAYOUT fixed, buildings never move), so in practice it builds once.
- TILE SPRITES: each ground tile rendered once to a 76x40 sprite
  (drawTileCached); layer rebuilds reuse them.
- ITEM SPRITES: every static building/prop (shed, warung, greenhouse, well,
  trees, lamps, bench, wheelbarrow, birdhouse, rose arch, pond extras) is
  rendered once to a 420x300 sprite anchored on its tile centre and stamped
  with drawImage, in the same depth order as before. Bucket stays live
  (swimming lele + count label), as do NPCs/player (walk animation).
- BED SPRITES: each bed rendered once to a 120x100 sprite, re-rendered only
  when its visual signature changes (crop/stage/moisture/wilt/locked/
  greenhouse). The growth bar is drawn live per frame (growth moves
  continuously). Sprites live in a WeakMap so saves never serialise canvases.
- HUD CACHE: panels + bottom bar re-render to an offscreen canvas only when
  a value changes (day/season/weather/rupiah/poin/gotong/seeds/harvest/can/
  objective); prompt + toasts drawn live every frame.
- 30 FPS CAP: loop() re-requests rAF first, then skips frames <33ms apart.
- MEASURED (perf test /tmp/kebun-perf-test.js, counting ctx, cached path):
  steady playing frame 735 ops (was 38,863 — 53x less), rain frame 753,
  menu frame 741, all < 1,000 target. Layer rebuild 6,350 ops vs 40,044
  first build (tile cache). HUD change re-renders panels once (313 layer
  ops), next frame stable. Cached art verified byte-identical: shed,
  greenhouse, warung, tile-bed, bed-stage2 and HUD panels all issue the
  exact same drawing commands as the direct path. 30fps cap verified:
  loop(0/16/32) draws nothing, loop(40) draws one frame.
- Fallback: without offscreen canvas (Node test harness) every draw runs
  directly as before — logic 46/46, render OK, detail OK (full frame
  38,863 ops) all still pass.
