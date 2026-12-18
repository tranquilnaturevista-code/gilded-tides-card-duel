[![make.fun](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/tranquilnaturevista-code/gilded-tides-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/tranquilnaturevista-code/gilded-tides-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

# Gilded Tides — Duel of the Sunken Court

An original card battler that runs in a desktop browser from static files, with
no network request. You are the **Dawn Keeper of the Gilded Reef**; across the
sunken court sits **Captain Vex of the Hollow Deep**. Both courts hold **30
life**. Your **Tide** energy grows by one every turn — spend it to summon
Ember ♥, Tide ♠, Thorn ♣ and Star ♦ creatures and cast spells, then send your
court crashing into Vex's. Sink the captain to 0 before the deep sinks you.

Entry for the [make.fun bounty "Make the best card game"](https://make.fun/bounty/best-card-game-20261218-0000)
($100, 50 paid places, free to enter).

## How to play

Open `game/index.html` in desktop Chrome (or serve the folder with
`node serve.ts` and open http://localhost:8080). No build step, no network.

- **Mouse:** click a card in your hand to play it; click a glowing creature,
  then click its target. Targeted spells work the same way: spell, then target.
- **Keyboard:** ← → choose a card, ↑ ↓ switch between hand and board, Enter
  confirms, Esc cancels, **E** ends the turn, **H** shows help, **M** toggles
  sound, **R** restarts after the duel.

## Rules of the court

- Tide ◆ refills each turn and its maximum grows by 1 (up to 10). A card's
  blue gem is its cost; the gold shield is attack, the red heart is health.
- Attacking creatures trade blows: each deals its attack to the other.
- **Guard** creatures must be attacked before anything behind them.
  **Rush** creatures strike the turn they arrive; others wait a turn.
- 21 original cards (16 creatures, 5 spells) across four suits, a 30-card
  deck, hand limit 8, board limit 5, and a growing fatigue toll if your deck
  runs dry. Captain Vex plays for favourable trades, answers threats with
  removal, and goes for your court whenever the way is clear.
- Synthesized WebAudio sound (no audio files), a title screen, a live table
  with both hands, life orbs and Tide crystals, and victory/defeat screens
  with duel statistics.

## Layout

- `game/index.html` — the whole game: markup, CSS art and JavaScript in one file.
- `main.ts` — Node 22 hand-in program: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`.
- `screenshots/` — four real renders of the game (title, table, victory, defeat).
- `serve.ts` — tiny local static server for play-testing.

MIT licensed; see `LICENSE`.
