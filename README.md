[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/honoka-citle/emberfall-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/honoka-citle/emberfall-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

# Emberfall — a roguelike deckbuilder

Entry for the make.fun bounty **Best Roguelike Deckbuilder Game**
([contest page](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)).

The Ashen King burned the kingdom to cinders. You are the last Ember Knight:
climb a branching map of battles, elites, rests, shops and treasure, build your
deck from 18 reward cards and 5 relics, and put out his fire.

## How to play

- **Map:** click a glowing node to travel — ⚔️ battle, 💀 elite, 🔥 rest
  (heal or upgrade a card), 🪙 shop (buy cards, remove a card), 🎁 treasure,
  👑 the Ashen King.
- **Combat:** you have 3 Energy and a hand of 5 each turn. Click a card, then a
  target if it needs one. Enemy **intents** above their heads show what they will
  do when you end the turn. Stack Vulnerable, Weak and Burn; Block absorbs damage.
- **Keys:** `1`–`5` select cards, `Space`/`Enter` ends the turn, `Esc` cancels,
  `M` mutes the synthesized sound.
- **After battles:** take gold and choose 1 of 3 cards (or skip). Elites and
  treasure grant relics. Beat the boss to win; hit 0 HP and you are ash.
- Add `?seed=N` to the URL to replay the exact same road.

## Run it

The game is a single self-contained file with no dependencies and no network
requests. Either open `game/index.html` in a browser, or serve it:

```
node serve.ts        # then open the local address it prints
```

To produce the submission output (game, screenshots, dossier):

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22, standard library only. Screenshots in `screenshots/` show the title,
a mid-battle moment, and the mid-run map.
