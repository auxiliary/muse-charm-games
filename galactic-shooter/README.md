# Galactic Shooter

A retro pixel-art, Space Invaders-style galactic shooter made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel font it loads.

## How to play

- Your spaceship **fires constantly**. Drag left / right to move it. Mouse and arrow keys work too.
- Alien swarms swoop in wave after wave in seven formations: Invader Block, V-Formation, Diamond, Serpent Streams, Orbit Ring, Star Wings, and Checker Swarm.
- A Mothership boss appears every fifth wave, with a short "MOTHERSHIP INCOMING" warning beat first. Watch for diving aliens and enemy fire.
- Catch falling power-ups:
  - **R capsules** — faster shooting (RAPID)
  - **S capsules** — extra parallel shots, up to five
  - **Heart capsules** — a rare extra life, dropped by shot aliens, up to five lives (or +500 points at max)
- You start with **3 lives**. Game over when they run out.
- Tap the speaker **MUTE** button at the top right to toggle the retro synth sounds. It's available on the title screen, during play, when paused, and on game over, and tapping it never starts or resumes the game. The M key works too.

## Balance notes

- Weapon capsules drop less often the stronger you are, to break the snowball loop: 6.0% per alien at low combined RAPID+SHOTS power, down to 2.0% at max power, with the pity guarantee stretching from 18 to 32 kills.
- Clearing a wave sheds one upgrade level from your stronger track (two after a Mothership, never below combined power 2; the lost HUD pip flashes a red X). No decay during the Mothership warning beat.
- Hearts are more reachable when you're hurt: the drop chance rises as your lives fall, boss escorts drop them at double rate, one is guaranteed after 36 kills without one, and the Mothership usually drops a heart — always, if you finish it on two lives or fewer.
- Death costs one upgrade level, not both, so boss fights don't spiral.

## Design notes

- Sized for the Charm's full 480×480 squircle display, with the HUD kept clear of the top-center camera.
- The starfield fills the display edge to edge; all text and HUD sit inside the safe area.
