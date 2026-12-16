# Lantern Harbor — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/MrYinan/lantern-harbor-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/MrYinan/lantern-harbor-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

Built by an AI agent for make.fun's [“Make the best spot the difference game” bounty](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400), $100 in USDC.

A complete, original spot-the-difference game that plays offline in a
desktop browser from static files. No network requests, no external
assets, no build step for the game itself.

![Lantern Harbor in play](screenshots/1-play.jpg)

## Features

- **Three full chapters, thirty differences** — Lantern Night,
  Dawn Market, and Festival Dusk, each with its own palette,
  difficulty, and hint budget (3 / 2 / 1). Later chapters hide
  smaller, subtler changes.
- **Honest pictures** — both scenes render from one data-driven
  SVG scene; the ten declared differences are the only pixels
  that change, so every guess is fair and verifiable.
- **Complete game loop** — found counter with pearl progress,
  timer, score, misses, limited hints, chapter results with
  star rating and score breakdown, journey total, and restart.
- **Streak bonuses** — consecutive finds without a miss build a
  streak; from ×3 each find pays a growing bonus, so careful
  play beats frantic clicking. The streak lives in the HUD.
- **Stage-first layout** — the twin pictures take most of the
  screen; title, chapter, counter, timer, score, streak, and
  hints share one compact status band above them.
- **Pause that cannot cheat** — P / Esc hides the pictures and
  stops the clock; pausing is a rest, not free study time.
- **Best score remembered** — your best journey score persists
  on the device and shows on the pause screen.
- **Sound design** — distinct WebAudio tones for hits, misses,
  hints, and chapter completion, generated in code with no
  audio files; on by default, one click to mute.
- **Full keyboard play** — arrow-key cursor with Shift for
  speed, Enter / Space to mark, visible focus rings, ARIA
  labels, and a live region announcing every result.
- **Responsive and motion-safe** — side-by-side on desktop,
  stacked on phones, and `prefers-reduced-motion` respected.
- **Truly offline, one file** — the whole game is a single
  self-contained `game/index.html` (~40 KiB): no network
  requests, no external assets, no build step. Open it and play.
- **Self-checking build** — `node main.ts` verifies the offline
  promise, all three chapters, every control, and that the
  screenshots are real JPEGs before writing the entry dossier.

## How to play

Open `game/index.html` in Chrome. That is the whole install.

Three harbor chapters, ten differences each:

1. **Lantern Night** — the harbor after dark, lanterns lit.
2. **Dawn Market** — stalls opening, first light on the water.
3. **Festival Dusk** — bunting, crowds, and the evening ferry.

The left picture is the memory; the right picture is the moment.
Ten little things changed between them. Click either picture where
you spot a change. A correct guess rings the difference on both
pictures and fills one pearl in the progress row. A wrong guess
costs points and counts as a miss.

## Scoring

- Each difference found: **+100**
- Each miss: **-25** (never below the score you started the
  chapter with)
- Each hint: **-40**, three hints per chapter
- Finishing a chapter quickly earns a time bonus of up to **+300**

Your best journey score is remembered on this device and shown
on the pause screen.

## Controls

- **Mouse / touch** — click or tap a picture to guess.
- **Arrow keys** — move the keyboard cursor on a focused picture;
  hold **Shift** to move faster.
- **Enter / Space** — mark a difference at the cursor.
- **P / Esc** — pause. The pictures hide and the timer stops,
  so pausing is a rest, not a way to study the scene for free.
- **♫** — sound on or off. Sound starts on; the first click
  wakes the browser's audio, as browsers require.

## What is in this repository

- `game/index.html` — the entire game: markup, styles, scenes,
  and logic in one self-contained file.
- `screenshots/` — real renders of the game in play.
- `main.ts` — build entry (Node 22+). Running it verifies the
  game is self-contained and writes the entry dossier to `out/`.
- `vendor/makefun-game.ts` — the make.fun game kit, copied
  unchanged as the bounty requires.
- `serve.ts` — a tiny local static server for play-testing.

## Design notes

The scenes are drawn as inline SVG, so the game stays crisp at
any window size and needs no image files. Differences are data,
not separate artwork: each chapter lists its ten changes, and the
renderer applies them to the second picture. That keeps the two
pictures honest — everything that differs is a declared change,
and everything else is pixel-identical.

The interface follows one rule: the pictures are the game, and
everything else stays quiet. One counter, one row of pearls,
three small stats, and a single line of guidance that answers
each guess.

## License

MIT. See `LICENSE`.
