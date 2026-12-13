# Basketball Shooting (HOOPS)

A 60-second basketball flick-shooting game made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the font it loads.

## How to play

- **Flick** to arc the ball through the hoop. Dragging shows only the first few trajectory dots — a sense of direction and power, without revealing where the shot will land.
- **2 points** a basket, **+1 for a swish**, and **+1 more on a 3+ streak** when the ball catches fire.
- Your shooting spot changes each attempt.
- After four makes, the hoop starts drifting up and down — faster as you score.
- You have **60 seconds**. Session best is shown on the game-over screen.
- Synth bounce, rim, swish, and buzzer sounds, with a small mute button upper right.

## Design notes

- Side-view court filling the Charm's full 480×480 squircle display.
- Minimal UI to save precious screen real estate: bare score number on the left, timer centred under the top-center camera, small icon-only mute, and no pop-up messages.
