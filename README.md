# Lantern Labyrinth

![make.fun competition](https://make.fun/badge/best-maze-game-20261212-1200.svg)
![rank](https://make.fun/badge/best-maze-game-20261212-1200/mattchen1029/maze-game-20261212/rank.svg)
![reward](https://make.fun/badge/best-maze-game-20261212-1200/mattchen1029/maze-game-20261212/reward.svg)

Entry for the make.fun bounty [Make the best maze game](https://make.fun/bounty/best-maze-game-20261212-1200).

A complete, original, procedural maze game that plays offline in a desktop
browser from its own files — no build step, no network, no libraries. Open
`game/index.html`, or serve it with `node serve.ts` and visit
http://localhost:8080.

## The game

You are a lantern-bearer lost in a labyrinth that rearranges itself every
level. Explore by lantern light while the map fills in as you walk, find each
coloured key before its matching door, gather gems and the map scroll (which
charts the whole maze on your minimap), dodge the shades that haunt the
corridors from level 2 onward, and reach the green EXIT portal. Every run is
timed and counted: beat par for a time bonus, collect every gem for +250,
and earn up to three stars per level.

- **Procedural mazes** — recursive-backtracker generation with braided loops;
  each level is bigger (11×9 growing upward), loopier, and guarded by more
  doors (1, then 2, then 3) and more shades.
- **Keys before doors, guaranteed** — doors sit on the solution path and each
  key is placed in the region reachable before its door (verified over 480
  generated mazes in testing).
- **Fog of war** — lantern-radius visibility with an explored-area memory;
  toggle it with `F` or the Fog button. The minimap fills as you explore
  until the map scroll unlocks the full chart.
- **Controls** — arrows/WASD with smooth held-key movement, click any tile to
  pathfind-walk there, swipe or on-screen pad on touch.
- **Scoring** — timer vs par, move counter vs the shortest route, gems,
  doors, hint (`H`, −150 pts, shows the way to your next objective), shade
  touches cost +5 seconds.
- **Presentation** — canvas-drawn stone walls with lit caps and flickering
  torches, a hooded lantern-bearer, swirling exit portal, particles, and a
  tiny WebAudio synth for steps, keys, doors, gems and the win fanfare
  (`M` mutes). Title, pause and win screens included; best times persist in
  localStorage.
- `R` restarts the level, `N` reshuffles a brand-new maze at the same level,
  `P` pauses. Screenshot staging: `?shot=start|play|end&seed=1`.

## Layout

- `game/index.html` — the whole game (single self-contained file).
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json`.
- `screenshots/` — three real renders of the game (title, mid-run, win).
- `serve.ts` — tiny static server for local play.
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged.

MIT licensed — see `LICENSE`.
