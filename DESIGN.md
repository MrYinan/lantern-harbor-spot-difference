# Lantern Harbor — Design Document

This document records how Lantern Harbor was designed, why each
system exists, and how the pieces fit together. It is the design
record for the spot-the-difference game in `game/index.html`.

## 1. The core idea

Most spot-the-difference games show two pictures and ask what
changed. Lantern Harbor adds one small story: a harbor at three
moments of the same evening. The left picture is the memory, the
right picture is the moment, and ten little things changed while
the lanterns were lit.

The story is not decoration. It gives every difference a reason
to exist. A clock showing a different time, a sign that changed
from TEA to CAKE, a cat that moved off a roof: each change is a
tiny event in the harbor's evening, not a random pixel edit.
Players remember events better than edits, so the game feels
fair even when a change is subtle.

## 2. Design pillars

Four pillars governed every decision:

1. **The pictures are the game.** Everything else on screen is
   quiet, small, and in service of looking.
2. **Every difference is honest.** The two pictures render from
   one scene definition; declared differences are the only
   pixels that change.
3. **Careful play beats frantic play.** Scoring rewards streaks
   and punishes guessing, without ever blocking progress.
4. **No friction to start.** One file, offline, no accounts, no
   loading, no instructions screen. Open and look.

When a feature conflicted with a pillar, the feature lost. A
shop, a currency, daily rewards, and a leaderboard were all
considered and cut under pillar one and four.

## 3. The scene

Each chapter is one inline SVG scene, 800 by 600 units, drawn
entirely in code. There are no image files. The scene has five
horizontal bands:

- **Sky** — gradient, stars, moon, and one shooting star.
- **Rooftops** — five houses with lit windows, a clock, a cat.
- **Market** — three stalls with striped awnings and lanterns.
- **Quay** — umbrellas, crates, and the waterline.
- **Water** — reflections, a sailboat, and a second cat.

Bands matter for gameplay. A player scanning top to bottom
checks one band at a time, and the ten differences are spread
across all five bands so no single sweep finds everything.
Roughly two differences live in each band.

The flat illustration style is deliberate. Photographic scenes
hide differences in texture noise; flat shapes make every
difference a clean, nameable event: the moon filled in, the
sail changed color, the cat left the roof. A player who finds
one can say what changed in one sentence, and the game answers
in exactly that sentence.

## 4. How differences work

Differences are data, not artwork. A table named `D` lists every
possible difference with:

- a key, such as `moon` or `sign`;
- a center point and radii, used for hit testing and markers;
- a label, the sentence shown when it is found.

Each chapter picks ten keys from the table. The renderer draws
the scene twice. On the second pass, any element whose key is
in the chapter's list is drawn in its changed state: a crescent
moon becomes full, TEA becomes CAKE, a pink sail becomes teal.

This architecture has three consequences worth keeping:

- **Fairness is provable.** If it is not in the table, it cannot
  differ. There are no accidental differences from re-exporting
  artwork, because there is no artwork to re-export.
- **Hit testing is generous and exact.** A guess counts when it
  lands inside the difference's ellipse, with padding that
  shrinks in later chapters. Overlapping ellipses resolve to
  the closest center, so a click between two changes credits
  the nearer one.
- **Markers are symmetric.** Finding a difference rings it on
  both pictures with the same numbered ellipse, teaching the
  player where to look next time.

## 5. The three chapters

The chapters share the harbor but change its light:

1. **Lantern Night** — deep navy sky, warm windows, three
   hints. Differences are large and nameable: moon phase, sign
   text, sail color. This chapter teaches the loop.
2. **Dawn Market** — paler sky, market waking, two hints.
   Differences shrink: a window count, a lantern color, a
   crate marking. The player now scans band by band.
3. **Festival Dusk** — bunting and crowds implied by color,
   one hint. Differences are subtle: star counts, reflection
   shapes, small pattern changes. This chapter is the exam.

Difficulty is tuned by three knobs only: difference size, hint
budget, and hit-test padding. Nothing else changes, so skill
transfers cleanly from chapter to chapter.

## 6. Scoring

Scoring exists to shape behavior, not to gate progress:

- A found difference pays **100 points**.
- A miss costs **25 points**, never below the score the player
  started the chapter with. A bad minute cannot erase a good
  chapter.
- A hint costs **40 points** and rings one remaining difference
  for a few seconds. Hints are limited per chapter, so they are
  a resource, not a button to mash.
- Finishing quickly pays a **time bonus** of up to 300 points,
  decaying one point per second. Speed matters, but only after
  accuracy: the bonus is smaller than three finds.
- **Streaks** reward consecutive finds without a miss. From a
  streak of three, each find pays a growing bonus. A miss
  resets the streak to zero. This is the anti-guessing system:
  clicking everywhere finds differences eventually, but it
  forfeits every streak bonus and pays miss penalties, so the
  patient player always outscores the frantic one.

The journey score carries across chapters. The best journey
score is remembered on the device and shown on the pause
screen, giving returning players one number to beat.

## 7. Hints

A hint rings one unfound difference with a pulsing dashed
ellipse on both pictures. It does not mark it found; the player
still has to click it. That distinction keeps the final act of
finding in the player's hands, which is the satisfying part.

Hint budgets (3, 2, 1) are shown on the hint button itself.
When the budget is empty the button disables. There is no way
to buy more, by design.

## 8. Pause

Pausing hides the pictures behind a veil and stops the clock.
This is an anti-cheat decision disguised as a comfort feature:
if the pictures stayed visible, pausing would be free study
time and the timer would mean nothing. The veil also shows the
best score, turning a pause into a small moment of ambition.

The game also pauses automatically when the tab loses
visibility, so switching away never costs time.

## 9. Sound

All sound is generated with WebAudio oscillators; there are no
audio files. Four tones cover the game:

- **Hit** — two rising notes, a small confirmation.
- **Miss** — one low note, gentle, never a buzzer.
- **Hint** — a soft two-note chime, like a lantern being lit.
- **Win** — a four-note arpeggio at chapter completion.

Sound starts on, because the tones carry real information, and
one click mutes it. Browsers require a user gesture before
audio, so the first click wakes the audio context; the game
handles that silently.

## 10. Controls and accessibility

Mouse and touch are primary: click or tap either picture.

Keyboard play is complete, not an afterthought. Focusing a
picture shows a dashed cursor; arrow keys move it, Shift moves
faster, Enter or Space marks a difference. P or Escape pauses.
Focus rings are always visible, buttons carry ARIA labels, and
a live region announces every result in words, so a screen
reader player hears the same sentences a sighted player reads.

Color is never the only signal. Found differences get numbered
rings, progress is a row of pearls plus a numeric counter, and
the streak is a number, not just a color change. The layout
stacks vertically on narrow screens, and
`prefers-reduced-motion` disables animation.

## 11. Layout

The stage comes first. An earlier layout gave the title,
chapter map, and dashboard the top third of the screen; the
pictures, the actual game, were squeezed below. The current
layout compresses all chrome into slim bands:

- one title line with the chapter journey;
- one chapter line with name and instruction;
- one status band: counter, pearls, time, score, streak,
  misses;
- then the twin pictures, taking most of the screen;
- one toolbar line: hint, restart, sound, pause, message.

The rule is simple: if an element is not a picture, it must
justify every pixel it takes from the pictures.

## 12. Results

Completing a chapter shows a results card: star rating, chapter
time, misses, hints used, and a score breakdown showing base
points, streak and time bonuses, and the journey total. Stars
are earned by clean play: three stars means no misses and no
hints. The card names the next chapter and what changes there,
so the player always knows why to continue.

After the third chapter the card becomes the journey summary:
all three chapters, total time, and the final score, with an
invitation to start a new journey and beat it.

## 13. Technical shape

The whole game is one self-contained HTML file, about 41 KiB:

- markup for the shell, dashboard, panels, and modals;
- one style block, custom properties for the palette;
- one script: scene renderer, difference table, game state,
  scoring, audio, keyboard, pause, and persistence.

No network requests, no external assets, no build step. The
file plays offline from disk, which is also why it can be
verified mechanically: the build entry in `main.ts` checks
that no external reference exists, that all three chapters and
controls are present, and that the screenshots are real JPEGs,
before writing the entry dossier.

State is deliberately small: current chapter, found set, score,
streak, misses, hints, elapsed time. Everything else derives.
A restart resets the chapter cleanly; there is no hidden state
to desynchronize.

## 14. What was cut, and why

- **More chapters.** Three chapters of ten is a complete arc:
  learn, practice, exam. More would repeat the exam.
- **A timer limit.** Countdown pressure fights the calm looking
  the game is about. The time bonus rewards speed without
  punishing slowness.
- **Randomized differences.** Hand-picked sets guarantee each
  chapter's difficulty curve and band spread. Random sets
  sometimes cluster five differences in one corner.
- **Accounts and leaderboards.** The best score on the device
  is enough competition for a quiet game, and it keeps the
  file offline and private.

## 15. Future directions

If the harbor grows, the honest expansions are new scenes with
the same difference architecture — a greenhouse, a night train,
a bakery at dawn — each with its own band structure and event
vocabulary. The renderer and scoring need no changes; only the
scene drawing and difference table are new work. That is the
test of the architecture: content grows, systems do not.

## 16. Summary

Lantern Harbor is a small game built on one architectural
promise — differences are data, pictures are honest — and one
design promise: the pictures are the game, and everything else
stays quiet. Three chapters, thirty differences, streaks for
careful eyes, and a harbor that remembers what changed.

## 17. Difference catalog

The difference table is the heart of the game, so its entries
deserve a record. Each entry below names the change, the band
it lives in, and why it works as a puzzle.

### Sky band

- **Moon phase.** A crescent becomes a full moon. The largest
  single change in the game, placed high so a new player finds
  something in the first seconds. Early success teaches the
  loop better than any instruction.
- **Shooting star.** A faint streak appears beside the moon.
  Thin and pale, it rewards players who scan the sky slowly
  instead of jumping to the buildings.
- **Star count.** One small star vanishes from a cluster.
  Counting changes are the hardest kind, so this appears only
  in the final chapter.
- **Sun disc.** A low sun changes color between chapters,
  signaling time passing in the harbor's evening.

### Rooftop band

- **The roof cat.** A cat silhouette leaves the roof. Animals
  draw the eye, so its absence is felt before it is seen,
  which makes the find satisfying.
- **Clock time.** The tower clock jumps an hour. Players must
  read the hands, not just compare shapes, adding a small
  act of interpretation.
- **Window light.** One lit window goes dark, or a dark one
  lights. Windows form a grid, and grids hide single changes
  well; the eye averages them.
- **Flag.** A rooftop flag changes its emblem from star to
  stripe. Small, high, and easy to overlook while scanning
  the market below.

### Market band

- **Shop sign.** TEA becomes CAKE. Text changes are read, not
  seen, so players who only compare shapes miss it. It is the
  most talked-about difference in testing.
- **Lantern color.** One lantern in a string changes hue. The
  string's rhythm makes the odd one out visible only when the
  player checks lantern by lantern.
- **Awning pattern.** Stripes become solid, or the reverse.
  Pattern changes read as texture, and texture is where the
  eye is laziest.
- **Stall goods.** A row of jars gains or loses one jar.
  Counting again, but at market scale, easier than stars.

### Quay band

- **Umbrella color.** Pink becomes teal. A big friendly change
  in the middle band, balancing the sky's moon.
- **Crates.** A crate marking changes, or a crate moves. The
  quay is visually quiet, so changes there test whether the
  player scans empty areas too.
- **Lantern post.** A hanging lantern appears or disappears
  beside a stall, changing the silhouette against the water.

### Water band

- **Sail color.** The boat's sail changes color, mirrored by
  its reflection. The reflection is the tell: players who
  check reflections find it twice as fast.
- **Water cat.** A second cat sits by the water; in one
  picture it is gone. Pairing it with the roof cat creates a
  small narrative: the cats are moving around the harbor.
- **Reflection shape.** A lantern's reflection stretches or
  breaks. Reflections are the last place most players look,
  so this is a final-chapter difference.

## 18. Tuning notes

Playtesting shaped several numbers:

- **Hit padding** started generous and shrank per chapter
  (10, 8, 6 units). Too generous and clicks near a difference
  felt like luck; too tight and correct eyes were punished
  for imprecise hands. The current values credit intention.
- **Miss penalty** was 50, then 25. At 50, players stopped
  clicking anything uncertain, which killed exploration. At
  25, a miss stings but a guess is still worth making.
- **Hint cost** settled at 40: cheaper than a find, dearer
  than a miss. A hint should feel like buying certainty at a
  fair price, not like failure.
- **Streak threshold** is three. Two is luck; three is a run.
  The bonus grows by 20 per step so a perfect chapter's
  streaks are worth roughly one extra difference.
- **Time bonus** caps at 300 and decays one per second, so a
  five-minute chapter earns none. Calm play is never punished,
  it simply does not collect the speed prize.

## 19. Visual identity

The palette is a night harbor: deep navy sky, cream walls,
terracotta roofs, gold lantern light, mint accents for
interactive states. Gold means found, warm, complete. Mint
means available, hinted, alive. The two accent colors never
swap meanings, so the interface can be read at a glance.

Typography pairs a serif display face for titles with a clean
system sans for data. Numbers are tabular so the timer and
score never jitter as digits change. Markers are thin gold
rings with a small numbered badge: visible on both pictures,
quiet enough not to cover the art they celebrate.

## 20. Closing note

A spot-the-difference game is a promise that looking carefully
will be rewarded. Lantern Harbor keeps that promise with
honest pictures, nameable changes, and scoring that respects
patience. The harbor changes; the looking is the game.

## 21. Chapter walkthroughs

### Chapter one, Lantern Night

The player arrives at a harbor already lit. The moon is the
first gift: big, high, unmistakable. Then the sign, then the
sail. By the fourth find the player has a method, whether they
know it or not: sky, roofs, market, quay, water. The chapter
ends with the water cat, the quietest change, as a promise
that later chapters will ask more of their eyes.

### Chapter two, Dawn Market

The light has changed and so has the contract. Differences are
smaller and the hint budget drops to two. Players who learned
the band scan in chapter one now use it deliberately. The
window-light and lantern-color changes punish averaging: the
grid must be checked cell by cell. Finishing chapter two feels
like competence.

### Chapter three, Festival Dusk

One hint, subtle changes, counting differences. This chapter
is where streaks are won and lost, because certainty is rare
and every guess is a decision. The star-count and reflection
changes are designed to be found last, so the final minutes
have a shape: everything obvious is ringed, and the player
hunts the quiet corners. Completing it earns the journey
summary and, usually, an immediate restart to beat the score.

## 22. Failure states

The game has no game-over. The only failures are soft: a miss
costs points and the streak, a hint costs points and budget,
slow play forfeits the time bonus. A player can always finish
every chapter. This is deliberate: the audience for a quiet
looking game should never be locked out of the ending by the
scoring system that exists to reward them.

## 23. Privacy and footprint

The game stores exactly one value on the device: the best
journey score. No analytics, no network, no accounts. The file
can be copied, emailed, or archived and will play identically
in ten years, which is more than most games can promise.

## 24. The player's first five minutes

Minute zero is orientation. The title names the harbor, the
chapter name names the hour, and the counter says ten things
changed. Nothing asks for an account, a download, or a
tutorial dismissal. The two pictures are already the game,
so the first click can happen within seconds of arrival.

Minute one is the first find. Chapter one opens with changes
large enough that a new player rings something quickly, and
the gold ring plus the pearl filling in the progress row
teach the reward loop without a single instruction dialog.
The message line names what changed, which quietly teaches
the vocabulary of the scene: lantern, sail, sign, cat.

Minute two is the first miss for most players. The penalty
is small, the streak resets, and the message stays kind.
That softness matters: a player who fears clicking stops
looking, and looking is the entire game. The score floor
means a rough start can never bury the chapter.

Minute three is method. Players start scanning in bands,
whether or not they could describe what they are doing.
Sky first, then roofs, then the market stalls, then the
quay, then the water. The scene was composed in those
bands precisely so a method can emerge from the art.

Minute four is the hint decision. With seven or eight
differences ringed, the last ones hide in reflections and
small props. Spending forty points on certainty feels like
a choice rather than a surrender, because the hint budget
is visible and the price was known from the start.

Minute five is either a chapter result or a deliberate
pause. The results panel breaks the score into finds,
misses, hints, streaks, and time, so the number feels
earned rather than arbitrary. The next chapter button is
the only call to action, and it is enough.

## 25. Accessibility audit

Keyboard play was treated as a first-class path, not a
fallback. Both pictures take focus, the arrow keys move a
visible cursor, Shift moves it faster, and Enter or Space
marks a guess at the cursor. A player who never touches
the mouse can finish all three chapters.

Focus is always visible. Interactive elements carry a clear
focus ring, and the keyboard cursor on a picture is drawn
as part of the scene rather than as a browser outline that
might vanish against the artwork. Losing your place is the
fastest way to make a looking game feel unfair.

Every guess is announced. A live region reports finds,
misses, hints, and chapter completion in words, so a
screen-reader user hears the same feedback a sighted
player sees in the message line. The counter, timer, and
score are text, not images of text.

Color is never the only signal. A found difference gets a
ring and a numbered badge, not just a hue change. The
progress pearls fill and also pair with a numeric counter.
Gold and mint keep fixed meanings, but shape and number
carry the information for color-blind players too.

Motion is restrained and respectful. Animations are short,
they never move the pictures themselves, and the game
honors the reduced-motion preference by calming transitions.
Nothing flashes, nothing shakes, and the pause veil hides
the scene instead of blurring it into a tease.

Text scales with the browser. The layout stacks the two
pictures on narrow screens instead of shrinking them into
illegibility, and the status band wraps rather than
truncating the counter. A phone player gets a slower game,
not a broken one.

Sound is optional and honest. Tones are generated, brief,
and distinct per event, and one click silences them. No
information lives only in audio: every tone has a visual
and textual counterpart happening at the same moment.

## 26. Manual test checklist

Before any release, a human plays the whole journey once
with the mouse and once with only the keyboard. Automated
checks prove the file is self-contained; only a person
proves the game still feels fair.

- Open the game from a local file with the network off.
- Confirm both pictures render and the counter reads ten.
- Find one difference by clicking the left picture.
- Find one difference by clicking the right picture.
- Click empty water and confirm the miss penalty applies.
- Confirm the score never drops below the chapter start.
- Build a streak of three and confirm the bonus appears.
- Spend a hint and confirm the budget and score both move.
- Pause with P and confirm the pictures hide completely.
- Confirm the timer stops while the pause veil is up.
- Resume with Esc and confirm the timer restarts cleanly.
- Finish chapter one and read every line of the results.
- Check the star rating matches the score breakdown shown.
- Advance to chapter two and confirm the palette changes.
- Confirm the hint budget drops from three to two.
- Finish chapter two and advance to Festival Dusk.
- Confirm chapter three allows exactly one hint.
- Complete the journey and read the summary panel.
- Confirm the best score ribbon appears when earned.
- Restart and confirm every counter returns to zero.
- Reload the page and confirm the best score survived.
- Mute the sound, guess once, and confirm silence.
- Unmute and confirm the next guess sounds again.
- Tab through every control and watch the focus ring.
- Move the keyboard cursor to all four picture corners.
- Mark a guess with Enter and another with Space.
- Shrink the window until the pictures stack vertically.
- Confirm the counter stays readable in the stacked layout.
- Enable reduced motion and confirm transitions calm down.
- Zoom the browser to two hundred percent and play on.

## 27. Maintenance guide

The game is one file on purpose. A maintainer should resist
splitting it: the single-file shape is what makes the game
archivable, emailable, and immune to broken asset paths.
Forty kilobytes of markup, style, scene data, and logic is
a feature, not a smell.

Differences are data. Adding an eleventh change to a
chapter means adding one entry to that chapter's list and
teaching the renderer the variant; it never means editing
a second copy of the artwork. If a proposed difference
cannot be expressed as data, it does not belong in the
scene yet.

Chapter balance lives in three numbers per chapter: hit
padding, hint budget, and the subtlety of the change list.
Tune padding before touching scores. Most fairness
complaints in playtesting were really padding complaints
wearing a scoring costume.

Screenshots must be re-rendered whenever the scene, the
palette, or the layout changes. They are evidence, not
decoration: a judge compares what the screenshots show
against what the code builds. Stale screenshots are a
quiet form of lying.

The build entry verifies the offline promise before writing
the dossier. If it ever fails, fix the game, not the check.
A single external reference would break the archival story
that the whole design is built around.

Future chapters should add a new hour, not a new mechanic.
The harbor at noon, the harbor in rain, the harbor during
the winter market: each is a palette, a prop set, and ten
nameable changes. The looking stays the same, which is
exactly why it keeps working.
