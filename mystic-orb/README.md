# Mystic Orb

A fortune-telling orb toy made for the Meta Muse Charm. Ask a question, shake, and the orb decides.

Open `index.html` in a browser, or run it as a Muse space on the Charm. It is a single self-contained HTML file — no build step, no dependencies beyond the fonts it loads. It also scales to phone and desktop.

## How it works

- **Shake** the device, **tap** the orb, **drag/flick** it, or press **Space**.
- A triangular die floats in deep blue liquid behind a brass-ringed window. A real physics simulation — buoyancy, liquid drag, slosh currents, tilt gravity, rim collisions with spin, rising bubbles — tumbles the die until it floats back and settles upright with your fortune.
- The answer text only ever changes while the die's face is turned away from the glass, like a physical die.
- Twenty original fortunes: ten affirmative, five hazy, five negative.
- Soft synthesized slosh and thunk sounds with a visible **MUTE** button.

## Design notes

- Sized for the Charm's full 480×480 squircle display, orb filling the screen, chrome kept clear of the top-center camera.
- Device-motion shake detection is wired in where the browser exposes it, with tap/flick fallbacks that always work.
