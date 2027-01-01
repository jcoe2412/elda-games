# Game URL Parameters

All twenty single-player games (`simon/index.html`, `tictactoe/index.html`, `connect4/index.html`,
`memory/index.html`, `breakout/index.html`, `tetris/index.html`, `puzzle/index.html`,
`code/index.html`, `naval/index.html`, `sudoku/index.html`, `words/index.html`,
`eights/index.html`, `mines/index.html`, `peaks/index.html`, `pingpong/index.html`, `snake/index.html`, `hedgehog/index.html`, `duck/index.html`, `monkey/index.html`, `hare/index.html` and `parking/index.html`) accept the following
query-string parameters. Parameters can be combined freely, e.g.:

    memory/index.html?lang=fr&voice=0&pairs=4

## Choices made in the companion app (`options` in games.json)

A game's `options` in `games.json` lists the parameters an admin can set for it in EldaRemote's
Manage Games card (Device settings): `param` (the query-string name), `label` ({en, fr, nl}),
`default`, and `choices` ([{value, label}]). EldaTV keeps the choices (config `games.options`,
{game id: {param: value}}) and adds them to the game's address when it starts it; a value that
is no longer among a game's choices is simply ignored by the game. Adding a choice to a game
needs no change in EldaTV or EldaRemote: declare it here and read the parameter in the game.

---

## `lang` — Interface language

| Value | Language |
|-------|----------|
| `en`  | English (default) |
| `fr`  | French |
| `nl`  | Dutch |

Affects all on-screen labels, status messages, and voice prompts.
The game title is also translated: Connect 4 → "Puissance 4" (fr) / "Vier op een rij" (nl).

---

## `voice` — Voice instructions (text-to-speech)

| Value | Behaviour |
|-------|-----------|
| *(absent)* or any value other than `0` | Voice **enabled** (default) |
| `0` | Voice **disabled** |

When enabled, the browser's built-in speech synthesis reads out key game
moments in the selected language.  A local (offline) voice is preferred
to avoid network requests; all phrases are pre-warmed on first interaction
so subsequent prompts play without delay.

Voice prompts are intentionally more verbose than the on-screen text, e.g.
"It's your turn! You play with X." rather than just "Your turn (X)".

Only messages directed at the player are spoken; AI-thinking and opponent-
turn messages are always silent.

### Memory-specific behaviour

The `pairs` parameter controls the grid size (Memory only):

| Value | Grid | Difficulty |
|-------|------|------------|
| `4`   | 4 × 2 (8 cards)  | Easy |
| `6`   | 4 × 3 (12 cards) | Medium **(default)** |
| `8`   | 4 × 4 (16 cards) | Hard |

Card size adjusts automatically — fewer pairs means larger cards.

---

### Simon-specific behaviour

When voice is **enabled**, the game pauses and waits for each prompt to
finish before continuing:

- "Watch carefully!" — spoken before the colour sequence begins; the
  sequence does not start until the phrase has finished.
- "Your turn!" — spoken after the sequence ends; player input is not
  accepted until the phrase has finished.
- "Wrong! Game over." — spoken immediately on a mistake.
- "Press any key to play again." — spoken ~2 s after a game over.

When voice is **disabled**, all voice-related pauses are removed and the
game transitions at full speed.

---

### Breakout-specific behaviour

The only two of the six games with real-time movement rather than turn-based play
(the others rely on the OS repeating a held key; these two need the paddle/piece to
move continuously while a key is held, so both add a `keyup` listener alongside the
usual single `keydown` one). Tuned deliberately gentle: a wide paddle, a constant
ball speed with no per-level speed-up, three lives, one 5×10 screen of bricks.
Voice speaks only at the meaningful transitions (ready, a life lost, win, game over,
press-again) — never on every bounce or brick.

### Tetris-specific behaviour

Standard 7-piece set with a shuffled-bag randomiser (no long droughts of one piece),
clockwise-only rotation with a small kick to the side if the naive rotation would
collide, and a soft-drop (hold ↓ to fall faster) — deliberately no hard-drop, to keep
the control set small. Gravity starts slow and speeds up gradually every 10 lines,
capped well short of typical arcade speed. Voice speaks only at the start and at
game over — not on every line clear, which would talk over the player's focus.

---

### Photo Puzzle-specific behaviour

A sliding puzzle made from one of the family's slideshow photos. Inside EldaTV the game asks its
host page for a photo (`elda_photo` {id} → `elda_photo` {id, blob}, a random slideshow photo,
upright, at most 1024 px, a different one from the last); with no answer within 3 s (an older
EldaTV, or the game opened outside Elda) it uses its own drawn countryside picture. The photo is
cut to a square: the middle of a landscape photo, the upper part of a portrait one (faces).

Made for the IR remote: only the arrows and OK. An arrow moves the empty space that way (↑: the
piece above it comes down into it, and so on). The whole photo is shown first with two buttons,
"Play" and "Another photo" (← → choose, OK confirms): nothing is mixed until the player chooses.
During a game OK shows the whole photo again with "Continue" and "Another photo". The photo also
stays beside the board.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `3` *(default)* / `4` | 3 × 3 (8 pieces) or 4 × 4 (15 pieces) |
| `numbers` | `0` | hides the small numbers on the pieces (shown by default) |

---

### Secret Code-specific behaviour

Find the hidden code in 10 tries. After each try: ● how many colours are right and in the right
place (green), ○ how many are in the code but elsewhere (orange). Each colour also has its own
symbol (♥ ● ▲ ★ ◆ ■ ✚), so it can be told apart without the colour. Made for the IR remote:
← → choose a space, ↑ ↓ change its colour, OK tries; the next try starts from the last one, so
only what needs changing is changed.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `3` / `4` *(default)* / `5` | spaces in the code; the colours are two more (5, 6 or 7) |
| `repeat`  | `1` | a colour may come back in the code (not by default) |

---

### Naval Battle-specific behaviour

Sink the computer's hidden fleet before it sinks yours. A miss passes the turn; a hit (or a sunk
ship) lets the same side fire again — the computer too. The ships are pictures seen from above
(`naval/ships/*.webp`, made with Google Gemini, background cut out): an aircraft carrier (5), a
battleship (4), a cruiser and a submarine (3), a patrol boat (2). Ships never touch
(not even by a corner), so the water around a sunk ship is marked at once. The fleet is placed at
random and shown first with "Play" / "Another placement" (← → choose, OK confirms). Then ← → ↑ ↓
aim at the computer's sea, OK fires; columns A–H (A–J) and rows 1–8 (1–10) name the squares, so
they can be called out ("B4!"). By default the computer fires at random until it hits, then
finishes that ship; `ai=smart` aims where the remaining ships can still be.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `8` *(default)* / `10` | 8 × 8 with ships of 4, 3, 3, 2 — or 10 × 10 with 5, 4, 3, 3, 2 |
| `ai`      | `easy` *(default)* / `smart` | how well the computer aims |

---

### Sudoku-specific behaviour

A fresh grid each time, generated in the page and checked to have exactly one solution. ← → ↑ ↓
move between the squares; OK on an empty (or own) square opens the list of digits under the grid
(1 … N and ✕ to erase): ← → choose, OK places it, Back closes the list (it only leaves the game when
no list is open). The printed digits can't be changed. A digit that clashes with another in its
row, column or block is shown in red; the cursor's row, column and block, and every square with the
same digit, are lightly highlighted. A clock shows the time taken. Keyboard: the digit keys place a
digit directly, Backspace / Delete erase.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `6` *(default)* / `9` | 6 × 6 (digits 1–6, blocks of 2 × 3, 16 shown) or the classic 9 × 9 (36 shown) |

---

### Word Search-specific behaviour

Find the hidden words of a theme (15 themes, each with about 20 words in en / fr / nl) in a grid of
letters. Each grid picks a theme (or the one chosen), a random handful of its words, places them at
random and fills the rest with the theme's own letters; every word can be read exactly once. The grid
uses capitals without accents (É → E, Œ → OE); the list beside it keeps the usual spelling. With the
remote: ← → ↑ ↓ move, OK on the first letter of a word, then OK on its last letter (a band follows the
cursor in a straight line); a word found keeps a coloured band and is struck through in the list.
Back with a first letter chosen only cancels it. Either end may be chosen first.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `8` *(default)* / `12` | 8 × 8, 6 words, across and down only — or 12 × 12, 10 words, in all 8 directions (about half of them diagonal, at least 3 per grid) |
| `theme`   | `random` *(default)* or a theme id | `fruits`, `vegetables`, `farm`, `wild`, `birds`, `flowers`, `colours`, `cities`, `countries`, `clothes`, `house`, `kitchen`, `jobs`, `sports`, `weather` |

---

### Crazy Eights-specific behaviour

"Huit américain" (fr) / "Pesten" (nl): a 52-card deck, 7 cards each against the computer. Play a
card of the same suit or the same value as the top card; an 8 can always be played and asks for a
suit (a chooser of the four suits, pre-set to the one you hold most of). Nothing fits: draw one card —
if it fits it may be played at once, else pass. The first to empty their hand wins; the pile is
shuffled back when the deck runs out. With the remote: ← → choose a card in the hand (the last place
in the row is Draw / Pass), OK plays it, ↓ draws; cards that can't be played are dimmed. A session
score is kept.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `rules`   | `simple` *(default)* / `special` | with `special`: a 2 makes the other draw two and miss their turn, a jack plays again |
| `ai`      | `easy` *(default)* / `smart` | the computer keeps its 8s, attacks when you are close to winning, asks for its best suit |

---

### Minesweeper-specific behaviour

"Démineur" (fr) / "Mijnenveger" (nl). Open every square without a mine; a number tells how many mines
touch that square (also diagonally), a 0 opens its neighbours by itself. The mines are laid at the
first opening, never under it nor next to it, so the first move always opens an area. With the
remote: ← → ↑ ↓ move, OK opens a bubble on the square — ⛏ Open (pre-selected), 🚩 Flag / Remove,
or ✕ Cancel — and OK again confirms: two presses, so a slip can't set off a mine. Back also closes
the bubble. Flags are only an aid (the field is cleared when every safe square is open); a flagged
square can't be opened until its flag is removed. A pad's X button and the keyboard's F plant a
flag directly. A boom shows every mine, the one hit in red, and crosses out wrong flags.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `size`    | `8` *(default)* / `12` | 8 × 8 with 8 mines, or 12 × 12 with 24 mines |

---

### Tri-Peaks-specific behaviour

"Trois sommets" (fr) / "Drie toppen" (nl). 28 cards lie in three peaks (rows of 3, 6, 9 and 10, the
bottom row face up); a card turns face up once both cards lying on it are gone. Take any face-up card
that is one higher or one lower than the card on the table (suits don't matter, a king and an ace
follow each other); it becomes the new card on the table. With the remote: ← → go through the cards
that can be reached, left to right, with the stock last; OK takes the card (or turns a new card from
the stock); ↓ turns a new card directly. The run counter grows with each card taken in a row and
restarts at each new card. The game is won when the three peaks are cleared, over when the stock is
empty and no card can be taken.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `hints`   | `1` *(default)* / `0` | with `1`, the cards that can be taken are outlined in green |

---

### Ping-pong-specific behaviour

"Ping-pong" (en, fr) / "Pingpong" (nl): the table seen from above, your red bat on the left, the
computer's black bat on the right: plain upright paddles drawn in code, so what you see is exactly
what hits the ball (a ball grazing a paddle's end still counts).
Only ↑ ↓ and OK are used, so it works on the simple remote too. ↑ ↓ move the bat as long as they are
held (keyboard / Bluetooth remote, or the gamepad's d-pad and stick); OK serves. Where the ball meets
the bat sets its angle; it gets a little faster with every hit of a rally and starts slow again at the
next serve. The serve changes every two points; the first to 7 points wins. The computer sometimes
misjudges a ball (more often on easy, and more as a rally gets long), so a game lasts about 2 to 3
minutes. Voice speaks only at the start and the end of a game.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | how well the computer plays, and how fast the ball goes (hard is meant for the grandchildren) |

---

### Snake-specific behaviour

"Le serpent" (fr) / "De slang" (nl). The four arrows steer (only on the classic remote: the simple one
has no ← →); the snake goes on by itself. A press is a turn, not a hold, and up to two quick turns are
remembered, so a fast U-turn isn't lost; turning straight back is ignored. The first arrow starts the game
(not ←, which would bite itself). Every apple makes it one longer and a little faster, up to the level's
top speed. The game ends when the head bumps into the body (or into an edge on normal and hard); OK
starts again after a short pause, so a held key does not restart at once. The best score is kept per
level in the browser (`localStorage`, key `elda_snake_best_<level>`). Everything is drawn in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | easy: 4 → 5.5 steps a second, the snake comes out the other side of an edge; normal: 5.5 → 9, edges stop it; hard: 7.5 → 13, edges stop it |

---

### Hungry Hedgehog-specific behaviour

"Le hérisson gourmand" (fr) / "De hongerige egel" (nl): our own maze-chase game. A hedgehog walks a
garden of hedges, eating berries (10 points); wasps fly out of their paper nest in the middle, one
after the other, and chase it. The four arrows steer (classic remote only); a press is remembered and
taken at the next crossing, and turning back works at once. A golden pear (one in each corner, 50
points) makes the hedgehog roll up into a spiky ball for a few seconds: the wasps turn pale and flee,
and a wasp it touches flies back to the nest (200, then 400, 800 … in one roll). Three lives; when
all the berries are eaten the next garden starts with slightly faster wasps. The best score is kept
per level in the browser (`localStorage`, key `elda_hedgehog_best_<level>`). The three characters are
Gemini pictures, cut out (`hedgehog.webp`, `ball.webp`, `wasp.webp`); the garden is drawn in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | easy: 2 slow wasps that follow the hedgehog, a 10 s ball; normal: 3 wasps, one cuts it off ahead, 7 s; hard: 4 quick wasps, two cut it off, 5.5 s |

---

### Mother Duck-specific behaviour

"Maman cane" (fr) / "Moeder eend" (nl): our own road-crossing game. Mother duck brings her five
ducklings, one at a time, from the field at the bottom to the five nests in the pond's reeds at the
top: first a road (bikes, cars, a tractor), then a river. Ducks swim, so the river doesn't drown her:
its current carries her sideways, and the danger there is the boats. Each arrow press is one hop
(classic remote); ↑ starts the game. From the river's last lane, ↑ takes her into the nearest free
nest within 1.5 squares; elsewhere the reeds stop her. Being hit costs one of three lives and sends
her back to the field. Five ducklings home = the next round, a little faster. Points: 10 for each new
row, 100 a duckling, 500 a round. The best score is kept per level (`localStorage`,
`elda_duck_best_<level>`). The six pictures (seen from above) are Gemini's, cut out; the scene is drawn
in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | how fast everything moves and how much room there is between two vehicles or boats (easy 0.65 × / 4.6 squares, normal 0.9 × / 3.7, hard 1.15 × / 3.0) |

---

### Coconut Monkey-specific behaviour

"Le singe et les cocos" (fr) / "Aapje en de kokosnoten" (nl): our own dodging game. Three palm trees,
and the monkey clings to the left or right of a trunk (six places). A coconut first shakes in the
leaves (a red ring shows where it will land), then drops. ← / ↑ move one place left, → / ↓ one place
right (round the trunk, or a jump to the next tree), OK switches to the other side of the trunk, so
the simple remote works too. A coconut on the head costs one of three lives (the monkey is dazed,
and safe, for 1.3 s); each coconut that lands on the sand is 1 point, a bunch of bananas caught is 5.
There is always a free place within one move. Over the first two minutes the coconuts come more
often and the shaking gets a third shorter. Best score per level (`localStorage`,
`elda_monkey_best_<level>`). The four pictures are Gemini's, cut out; the beach is drawn in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | warning and fall time, how often, how many at once (easy 1.35 s + 1.15 s, every 1.7 → 0.75 s, 2 at once; normal 0.75 + 0.85, 1.2 → 0.5, 3; hard 0.5 + 0.65, 0.85 → 0.36, 4) |

---

### Hopping Hare-specific behaviour

"Le lièvre sauteur" (fr) / "De springende haas" (nl): our own one-button runner. The hare runs
through a meadow by itself; OK (or any arrow, any pad button except back) makes it jump. Logs and
stones must be jumped over; on normal and hard a bird sometimes flies low, and the hare runs safely
under it but hits it when jumping. Carrots float over some obstacles (caught by the jump) or lie on the
grass. A press up to 0.15 s before landing still counts. A bump costs a life and the hare blinks, safe,
for 1.6 s. Points: 1 per obstacle passed, 5 per carrot. Over three minutes the meadow speeds up and
obstacles come closer together, but never closer than a jump and a breath. Best score per level
(`localStorage`, `elda_hare_best_<level>`). The five pictures are Gemini's, cut out; the meadow is
drawn in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | speed, gaps, jump and lives (easy 200 → 290 px/s, slow floaty jump of 1.25 s, no birds, 5 lives; normal 280 → 410, 0.92 s jump, birds, 3 lives; hard 340 → 500, 0.8 s jump, more birds and double logs, 3 lives) |

---

### Full Car Park-specific behaviour

"Le parking complet" (fr) / "De volle parking" (nl). Cars stand in all directions; each one drives only
straight ahead, the way the arrow on its roof points. Choose a car with ← → ↑ ↓ (classic remote only)
and press OK: with a clear way ahead it leaves, otherwise it bumps into the car in the way (framed in
red), honks and goes back. There is no time limit and the game can't be lost: every car park is built
backwards, so it can always be emptied, and a car that leaves only makes room, so no choice gets the
player stuck. Bumps are counted; none at all is a perfect game. An arrow goes to the nearest car that
way; where that would leave a car out of reach, an arrow is redirected to it. Everything is drawn in code.

| Parameter | Value | Effect |
|-----------|-------|--------|
| `level`   | `easy` *(default)* / `normal` / `hard` | 10 cars on 8 × 6, 18 on 10 × 7 or 30 on 13 × 8; on easy the way ahead of the chosen car is lit, and after two bumps in a row a car that can leave gets a green frame |
