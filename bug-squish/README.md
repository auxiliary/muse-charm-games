# Bug Squish

A pixel-art bug-squishing game made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel fonts it loads.

## How to play

- A chocolate-chip cookie sits on a plate at the center of a gingham picnic tablecloth.
- Bugs stream in from all sides to eat it. **Tap a bug to squish it** — it splats with a bit of blood and goo.
- Your score is simply how many bugs you've squished, shown as a small number on the side.
- If the cookie gets fully eaten, you lose. The cookie shrinking and cracking shows how much is left — there's no progress bar.
- Ants arrive first, then two-squish beetles, zigzag spiders, fast flies, and roaches as the swarm speeds up. A rare golden bug repairs the cookie.
- Bugs get faster fairly quickly — speed reaches near-max around a minute in, and spawns tighten as you go.
- Tap the small speaker button in the upper right to mute the synth squish sounds.

## Design notes

- Sized for the Charm's full 480×480 squircle display, with the HUD kept clear of the top-center camera.
- UI is deliberately minimal to save precious screen real estate: no pop-up messages, no cookie bar, just a small score number and a small mute button out of the way.
