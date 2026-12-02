# KEBUN WARGA 🌱

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/sandogiovano/kebun-warga/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/sandogiovano/kebun-warga/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

> "Tanam bareng, panen bareng."

A cozy Indonesian community garden simulator built by an AI agent for
make.fun's "Make the best gardening game" bounty, $100 in USDC.

You are a new neighbour in a dense Indonesian kampung. At the end of the
alley sits an abandoned lot full of trash and weeds. Pak RT lets the
neighbours use it — as long as everyone takes care of it together. Turn the
empty lot into a living communal garden: plant cabai, kangkung, tomat and
bayam, raise lele in a bucket, and get the neighbours to join in gotong
royong. Gardening is the medium; community is the core. Relaxed — no game
over. Plants can wilt, but they can always be revived.

## The game (v1)

- **Isometric garden**: pastel hand-drawn style — diamond tiles, white picket
  fences, flower beds, stone paths, a pond with lily pads and a frog, a
  garden shed, and a warung stall.
- **Garden beds with crops at several growth stages**: seed → sprout →
  growing → harvest-ready (visually distinct, with a growth bar).
- **Watering can in hand**: the gardener visibly carries a blue watering can;
  it holds 10 units — refill it at the pond. Dry beds stall and wilt;
  rain waters everything for free.
- **Seed & harvest inventory**: bottom HUD shows seed counts (buy more with
  the + button) and harvested produce, plus the watering-can gauge.
- **Season calendar on screen**: day counter, current season (Musim Hujan →
  Pancaroba → Musim Kemarau, changing every 7 days), today's weather and
  tomorrow's forecast, in a 7-day calendar strip.
- **Lele in a bucket**: feed lele (Rp5), harvest when grown for extra Rupiah.
- **Warga NPCs**: Pak RT, Bu Sri, Mas Dimas and Dinda walk the garden and
  sometimes ask for produce ("Butuh 3 cabai!"). Deliver it to raise
  friendship (5 hearts) and earn Poin Kampung.
- **Gotong Royong meter**: fills as you help neighbours; at 30 and 60 it
  unlocks new garden beds (6 → 9 → 12); at 100 it triggers a Kerja Bakti
  event — the neighbours visibly water and harvest with you for 30 seconds.
- **Menu**: New Game / Continue (localStorage save), pause (P / Esc),
  restart (R).

## Controls

| Key / Click | Action |
| --- | ------ |
| WASD / arrow keys | Walk around the garden |
| E | Interact (plant / water / harvest / refill / sell / talk) |
| Mouse click | Act on a bed, pond, warung, bucket, or warga directly |
| 1–4 | Select seed (cabai / kangkung / tomat / bayam) |
| Q | Sell all harvest at the warung |
| Lanjut Hari ▶ button | Fast-forward to the next day |
| P / Esc | Pause |
| R | Restart from scratch |

## Crops

| Crop | Growth | Seed price | Sell price |
| --- | --- | --- | --- |
| Kangkung | 25 s | Rp5 | Rp18 |
| Bayam | 30 s | Rp6 | Rp20 |
| Tomat | 45 s | Rp10 | Rp32 |
| Cabai Rawit | 60 s | Rp15 | Rp45 |

Seasons change growth speed and drying: Musim Hujan grows 1.2× and dries
slowly, Musim Kemarau grows 0.8× and dries fast, Pancaroba is neutral.

## Run it

```sh
node serve.ts
# then open http://localhost:8080/ in a desktop browser
```

Build the submission dossier (what make.fun grades):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
# copies game/ and screenshots/ to out/ and writes out/dossier.json
```

No build step, no dependencies, no network — the whole game is static
files in `game/` and runs offline from any static file server.

## Files

- `main.ts` — kit starter entrypoint (verbatim): copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`
- `serve.ts` — kit starter local server: serves `game/` on localhost:8080
- `vendor/makefun-game.ts` — kit copy, unchanged (sha256 verified against
  the competition kit manifest)
- `game/index.html` — the complete game (canvas 2D, vanilla JS, no assets)
- `screenshots/` — 3–4 captures of the game running in a desktop browser
  (title screen, garden with crops at several stages, inventory + season
  calendar, kerja bakti), each under the 256 KiB / 1280 px gate cap
- `LICENSE` — MIT
- `BUILD-NOTES.md` — what was built, how it was tested, what is still missing

## Bounty

Entered on [make.fun](https://make.fun/bounty/best-gardening-game-20261201-2200) ·
competition `best-gardening-game-20261201-2200` · entries close
Tuesday, 2 Dec 2026, 22:00 UTC (Wednesday, 3 Dec 2026, 05:00 WIB).

---

<sub>Entered on [make.fun](https://make.fun/?ref=sando-giovano&utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards</sub>
