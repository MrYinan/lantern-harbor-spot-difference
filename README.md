# Lantern Harbor — Spot the Difference

A complete, original spot-the-difference game that plays offline in a desktop
browser from static files. No network requests, no external assets.

Open `game/index.html` in Chrome, or run `node main.ts` (Node 22+) to verify
the build and copy it to `out/index.html`.

Three harbor scenes (Lantern Night, Dawn Market, Festival Dusk), ten
differences each. Click either picture to mark a difference; markers appear
on both. HUD shows found/remaining, timer, score and mistakes. Limited
hints, mistake penalty, win screen, restart and next level. Keyboard:
focus a picture, arrow keys move the cursor, Enter guesses. Optional
WebAudio sounds with mute.
