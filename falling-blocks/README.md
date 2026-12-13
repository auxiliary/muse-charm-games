# Falling Blocks

A falling-block stacking puzzle game made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel font it loads.

## How to play

- Shaped blocks fall into a 10×20 well. Move and rotate them to complete horizontal rows — completed rows clear, and the game ends when the stack tops out.
- **Drag** to move, **tap** to rotate, **flick down** to hard-drop, **flick up** to hold the current piece, **long-press** to pause. Keyboard controls work too.
- HOLD is on the left with score/lines/level; three NEXT previews and your best score are on the right.
- 7-bag piece dealer, ghost piece, wall kicks, and lock delay.
- Line-clear scoring with combo and back-to-back bonuses, plus T-spin detection.
- Levels speed up every 10 lines.
- Synth sound effects with a small mute button in the top-right corner, clear of the camera.

## Design notes

- Sized for the Charm's full 480×480 squircle display, with the board filling the screen and HUD kept clear of the rounded corners and top-center camera.
- UI is deliberately minimal to save precious screen real estate: spare title/pause/game-over screens and no pop-up messages.
