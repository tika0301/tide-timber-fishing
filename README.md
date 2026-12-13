# Tide & Timber — a fishing day 🎣

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/tika0301/tide-timber-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/tika0301/tide-timber-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

An original, dependency-free fishing game in a single HTML file, built for
the make.fun **"Make the best fishing game"** bounty. Open it and
you are already fishing: no press-start screen, no downloads, no network,
no assets. All art is drawn on a canvas, all sound is tiny WebAudio bleeps.

## Play

Open `game/index.html` in any modern browser, **or** serve the folder with
any static file server:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/game/
```

`main.ts` is the make.fun hand-in program (Node 22, standard library only):
it copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Add `?seed=your-lake` to the URL for a custom lake, or use the 🌱 Seed
button in game. Without a seed you get today's daily lake — everyone who
opens it on the same day shares the same luck.

## How to fish

1. **Aim.** Where you throw matters: the reeds on the left are shallow and
   shy, open water is honest, the far right is deep. Move the boat with
   `←`/`→`, choose bait depth with `↑`/`↓` (or pointer height).
2. **Cast.** Hold mouse / touch / `Space` to charge power, release to throw.
3. **Wait.** Nibbles are lies. When the red **!** pops, press immediately to
   set the hook — shy species give you a shorter window, and striking at a
   nibble scares them off entirely.
4. **Fight.** Hold to reel, release to ease off. Keep line tension in the
   white band: red snaps the line, fully slack shakes the hook loose.
   Fish run, thrash, and rest — reeling into a run is how lines die;
   reeling while a fish rests is how trophies land. Watch its stamina bar.
5. **Sell & upgrade.** Press `S` for the shop/market, `L` for the logbook.

## What's in the lake

- **17 species** — from Silver Minnow to the legendary Sunken King — each
  with its own rarity, weight range, preferred zone and depth, active
  hours, favourite bait, and temperament (shy / calm / bold / bruiser).
  The logbook (`L`) records catches and personal bests, and hints where
  and when to hunt what you haven't found.
- **A living day.** Time flows from dawn to deep night; the sky, sun, moon,
  stars, and which species are awake all change. Weather rolls in — rain
  wakes surface fish, golden hour stirs the rare ones.
- **Progression.** Sell fish for coins; upgrade rod (cast further, pull
  harder), line (survive higher tension), boat (reach the deep), and creel
  bag (carry more). Level up to unlock baits: worm → shiny lure → sweet
  corn → glow grub. Rotating quests pay bonus coins.
- **Visible life.** Fish swim under the surface, birds cross the sky,
  reeds sway, rain dimples the water, and your hooked fish circles the
  bait before it bites.
- **Persistent progress** in `localStorage` (coins, gear, logbook, bests).
  Deterministic seeded randomness: the same seed reproduces the same lake.

## Controls

| Input | Action |
|---|---|
| Hold + release (mouse/touch/`Space`) | Charge and cast |
| Press on **!** | Set the hook |
| Hold / release during fight | Reel / ease off |
| `←` `→` or `A`/`D` | Move boat |
| `↑` `↓` or pointer height | Aim bait depth |
| `1`–`4` | Choose bait (level-gated) |
| `S` / `L` / `Esc` | Shop / logbook / close |
| `M` | Mute |

## Files

- `game/index.html` — the entire game (HTML + CSS + JS inline, offline).
- `main.ts` — the make.fun hand-in program: copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`.
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged.
- `screenshots/` — screenshots of the game (the first by name is the cover).
- `LICENSE` — MIT.

## License

MIT — see `LICENSE`.
