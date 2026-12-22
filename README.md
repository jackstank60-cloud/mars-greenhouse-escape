# 🌿 Last Shift in the Mars Greenhouse

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/jackstank60-cloud/mars-greenhouse-escape/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/jackstank60-cloud/mars-greenhouse-escape/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

A complete, original one-room escape game that plays offline in a desktop browser.
Sol 4217 on Mars: main power is out, the greenhouse airlock is sealed, and a dust
storm is coming. One room, three locks, one way out.

## The room

Everything happens in a single frame: a Mars base greenhouse with a huge arched
window onto the red desert, tomato shelves under pink grow-lights, O₂ tanks, a
star-chart poster, a stopped wall clock — and the sealed airlock.

## The three locks

1. **Tool cabinet 🔒** — a brass key glints under the curled corner of the rug.
   Inside the cabinet hangs a UV torch.
2. **Seed safe · keypad 🔒** — shine the UV torch on the star-chart poster and a
   4-digit code blazes out: the sol number that was hidden in plain sight on the
   wall counter all along. The safe holds a power fuse.
3. **O₂ console · pressure dial 🔒** — insert the fuse, then turn the oxygen
   pressure dial to the value on the sticky note (68%) to equalise and cycle
   the airlock open.

## Features

- Click-to-search hotspots with zoom panels for every puzzle (rug, cabinet,
  poster, clock, keypad, dial, door)
- Always-visible inventory bar: select an item, then click where to use it
- Keypad with on-screen buttons and physical keyboard support, forgiving
  wrong-code feedback, no lockout
- Pressure dial with slider, −/+ buttons and arrow keys, live gauge in the room
- Progressive hint button, escape timer, lock tracker, reset
- Synthesized WebAudio sounds (no audio files), hand-drawn SVG scene
  (no external assets, no network requests)
- Win screen with time, hints used and a star rating

## Play

Open `game/index.html` in a desktop browser — that's it. No build step, no server.

For the make.fun grader: `node main.ts` (Node 22.18+) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` using the
vendored `vendor/makefun-game.ts`. Locally:
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`

## Screenshots

1. `screenshots/1-room.jpg` — the whole greenhouse: window, locks, inventory
2. `screenshots/2-uv-code.jpg` — UV torch revealing the hidden code
3. `screenshots/3-dial.jpg` — O₂ pressure dial on the powered console
4. `screenshots/4-escape.jpg` — airlock open, escape complete

## License

MIT — see `LICENSE`.
