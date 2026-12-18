# Mow Patrol

A pixel-art lawn-mowing puzzle game made for the Meta Muse Charm, in the style of Sokoban meets Hitman Go.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel fonts it loads. It also scales to phone and desktop.

## How to play

- Mow **every tile of tall grass** on the lawn. Mowed grass turns into neat light/dark stripes.
- **Swipe** (or tap an adjacent tile) to step. Arrow keys / WASD work too.
- Enemies move **exactly one step per move you make** — nothing moves while you think. Their next tile is highlighted with an arrow; red means it's yours.
- **Tap the mower to wait** a turn and let a patrol pass. Bumping into a wall advances nothing.
- Eight levels introduce one threat at a time: a pacing dog, two dogs, a rotating sprinkler, sprinkler + dog, a bee that chases the tile you just left, a loop-walking neighbor with a pushable gnome, and a finale combining everything with a wheelbarrow.
- Sprinkler rules: **solid blue tiles are wet right now** — stepping or waiting in them soaks you immediately. **Hollow dashed tiles** show where the spray turns to after your move; ending your turn there soaks you too. Any wetness is a failure.
- Push gnomes and wheelbarrows Sokoban-style to reach grass behind them.
- Unlimited **UNDO** and **RESET** in the bottom bar, level arrows, par move counts with star ratings, synth sounds with a visible **MUTE** button.

## Design notes

- Sized for the Charm's full 480×480 squircle display, board filling the screen, chrome kept clear of the top-center camera.
- Every level is solver-verified beatable, modeling enemy movement, waiting, and pushing; pars sit just above the solver's best solutions.
- Detailed pixel art: layered tall-grass tufts painted uniquely per tile, sheened mow stripes with a crisp cut edge, and individually painted flower pots.
