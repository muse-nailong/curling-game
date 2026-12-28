# curling-game — House of Stone

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125) [![rank](https://make.fun/badge/best-curling-game-20261228-2125/muse-nailong/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard) [![reward](https://make.fun/badge/best-curling-game-20261228-2125/muse-nailong/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete curling match in one offline page: you are RED, the CPU skip is
YELLOW, and every end is eight stones a side aimed at the house. Real rules
throughout — the hammer (last stone) passes to the team that did not score,
a blank end keeps it, and only the team closest to the button scores, one
point per stone inside the opponent's best.

## How to play

- **Drag on the ice** to aim and set power (the dotted line previews the
  curling path and where the stone should rest), **release** to deliver.
  The white tick on the power meter is draw weight to the button.
- **Brush while the stone runs**: sweep the mouse just ahead of it. The
  shining brush trail cuts friction, so the stone travels farther and
  curls less — rescue a light throw or hold a line.
- **Q / E** (or the mouse wheel) choose the curl direction; **arrow keys**
  fine-tune angle and power; **Space / Enter** throws; **R** restarts;
  **M** mutes the synthesized granite clicks.
- Stones curl harder as they slow, collide elastically (takeouts and
  raises work), and are removed if they stop short of the hog line, pass
  the back line, or leave the sheet.
- The AI skip reads the house: it draws to the button, guards when it is
  counting, and plays takeout weight on your shot stone — with human error.
- Pick 2, 4, 6 or 8 ends on the menu. Tied after the last end? An extra
  end decides it.

## Run it

Open `game/index.html` in any desktop browser — no build, no network, no
external assets; the ice, crowd, stones and sounds are all generated in
the page.

To produce the make.fun hand-in bundle (copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` via the vendored kit
library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Layout

- `game/index.html` — the whole game (canvas 2D, physics, AI, HUD, menu)
- `screenshots/` — house, delivery, brushing and scorecard renders
- `main.ts` — entry checks plus the dossier hand-in
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
