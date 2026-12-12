# Scoundrel

The solo dungeon-crawler card game by Zach Gage & Kurt Bieg, in pixel art for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel fonts it loads.

## How to play

- You start with **20 HP** and face a **44-card dungeon** (a standard deck with the red face cards and red aces removed).
- Each **room is 4 cards**. Resolve 3 of them, in any order — the 4th card stays and is joined by 3 new cards to form the next room.
- **AVOID** a room to bury all 4 cards at the bottom of the dungeon and draw a fresh room — but never twice in a row.
- **♣ ♠ Monsters** — fight bare-handed and take their full value in damage, or use your weapon and take the difference.
- **♦ Weapons** — equip one at a time. A weapon can only kill monsters of *strictly lower* value than the last monster it killed, so it wears down over time. Your last kill is stacked on the weapon, with the next-kill ceiling shown.
- **♥ Potions** — heal their value, capped at 20 HP. Only one potion per room heals; extra potions in the same room are wasted.
- Tapping a monster offers weapon vs. bare-hands with the exact HP cost. There's an undo within the current room for mis-taps.
- Survive the whole dungeon to win; die and your score is your HP minus the monsters left. Winning adds a final-potion bonus.
- Synth sound effects with a small visible mute button, plus a rules screen.

It's as brutal as the original — expect to die a lot.

## Design notes

- Sized for the Charm's full 480×480 squircle display, with the HUD kept clear of the top-center camera.
- UI is deliberately minimal to save precious screen real estate.
