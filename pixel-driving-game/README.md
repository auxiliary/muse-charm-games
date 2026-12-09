# Pixel Drive

A pixel-art, old-school top-down driving game made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel font it loads.

## How to play

- The road scrolls under your car. Your car stays at the same height on screen.
- **Drag left / right** anywhere on the screen to steer between the three lanes. Tap a side to hop a lane. Arrow keys work on desktop.
- Dodge traffic cars, taxis, police cars, trucks, cones, barrels, and barriers.
- You have **3 lives**. Any obstacle costs **1 life**.
- Rare pixel hearts appear like coins — drive over one to regain a life, up to the 3-life max.
- Coins and near-miss bonuses add to your score. Speed and traffic density ramp up over time.
- Game over when your lives run out. Tap to retry.

## Design notes

- Sized for the Charm's round 480×480 screen, with no scrolling.
- All obstacles travel at the same speed, so they can't catch up and overlap each other.
- Obstacle rows always leave at least one lane open, with at least about a car length of space between rows, so there's always a way through.
