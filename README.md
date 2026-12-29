# Button & Brush — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Wahyu2003/button-and-brush-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Wahyu2003/button-and-brush-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

A complete curling match in the browser: 4 ends, 8 stones each, against
the Frostbyte AI skip. Draw around guards, freeze on shot stone, peel the
house with takeouts — and sweep your stone farther and straighter while
it slides.

## How it plays

- Aim with the mouse; the dotted line previews the curl.
- Hold SPACE (or the throw button) to charge weight, release to throw.
  The weight meter is zoned like a skip calls it: guard, draw, tap,
  takeout, peel.
- Hold S (or the sweep button) while your stone slides: sweeping cuts
  friction and straightens the line, leaving a brush trail on the ice.
- Q/E switch in-turn / out-turn. Arrow keys fine-tune aim and weight.
- Real rules: hog line, back line, free guard zone (guards protected
  until five stones are played), hammer passes to the team that did not
  score and stays on a blank end, only the closest team scores.

## The ice physics

Friction rises as the stone slows, so a draw holds its line early and
hooks late, the way real stones curl. Collisions are elastic with
tangential spin transfer, so hit-and-roll and raise shots behave.
The AI skip solves every candidate shot — draw, guard, freeze, raise,
takeout, peel — by simulating it on the same physics and scoring the
position it leaves, hammer context included.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts
```

Hand-in (writes `out/dossier.json` with the vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Static files only, no build step, no network requests, no libraries.
Sound is synthesized with WebAudio. MIT licensed.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
