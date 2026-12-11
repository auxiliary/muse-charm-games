# Galactic Shooter

A retro pixel-art, Space Invaders-style galactic shooter made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel font it loads.

## How to play

- Your spaceship **fires constantly**. Drag left / right to move it. Mouse and arrow keys work too.
- Alien swarms swoop in wave after wave in seven formations: Invader Block, V-Formation, Diamond, Serpent Streams, Orbit Ring, Star Wings, and Checker Swarm.
- A Mothership boss appears every fifth wave. Watch for diving aliens and enemy fire.
- Catch falling power-ups:
  - **R capsules** — faster shooting (RAPID)
  - **S capsules** — extra parallel shots, up to five
- You have **3 lives**. Game over when they run out.
- Double-tap to mute the retro synth sounds.

## Design notes

- Sized for the Charm's full 480×480 squircle display, with the HUD kept clear of the top-center camera.
- The starfield fills the display edge to edge; all text and HUD sit inside the safe area.
