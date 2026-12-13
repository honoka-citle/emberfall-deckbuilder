# Emberfall — strategy

A complete roguelike deckbuilder in one self-contained HTML file: no libraries, no
network requests, everything (art, sound, logic) generated in code.

## Design choices

- **A full run, not a demo.** Branching map with battles, elites, rests (heal or
  forge-upgrade), a shop (buy cards / remove a card), treasure, and a boss — the
  whole loop a deckbuilder judge expects, winnable and losable in ~10 minutes.
- **Readable combat.** Enemy intents (attack/defend/buff/debuff) sit above each
  enemy, statuses are icon chips with counts, and the combat log narrates every
  effect. Cards can be clicked or played with number keys; Space ends the turn.
- **Build variety from a tight pool.** 18 reward cards across attack/skill/power
  and three rarities: multi-hit, Vulnerable/Weak/Burn stacking, draw and energy
  engines, two scaling powers, and big rare finishers. Upgrades, card removal and
  5 relics let two runs with the same seed diverge.
- **Original everything.** Names, enemy silhouettes (inline SVG shapes with
  gradient fills and glowing eyes), card motifs and the ember visual theme are all
  invented for this entry. Sound is WebAudio-synthesized; nothing is sampled.
- **Seeded runs.** `?seed=N` reproduces the same map, enemies and rewards, so a
  judge can replay a road. Screenshot states (`?shot=start|play|end`) render the
  title, a mid-battle moment and the mid-run map without input.

## Balance notes

Enemy HP scales gently by map row; elites and the boss use multi-intent patterns
that force defensive turns. The starter deck (5 Strike, 4 Defend, 1 Ember Slash)
plus early common rewards clears the first rows, while Burn/Vulnerable stacking
and powers carry the late game. Rests before the boss and the shop's card removal
give losing runs a way back. A full run is 9 map rows — roughly 6–8 fights — so a
single sitting stays snappy while still allowing a real build to come together.
