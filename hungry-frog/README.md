# Hungry Frog

A pixel-art frog platformer made for the Meta Muse Charm. Your energy drains fast — eat bugs with your long tongue or flop.

Open `index.html` in a browser, or run it as a Muse space on the Charm. It is a single self-contained HTML file — no build step, no dependencies beyond the pixel font it loads. It also scales to phone and desktop.

## How to play

- Hop across lily pads, logs and rocks over the pond. The camera follows; gaps widen as you go.
- **Energy drains constantly** — 3.4/sec at first, rising to 5.6/sec with distance. The frog visibly pales, droops and deflates as it runs low.
- Eat to refill: fly **+14**, beetle **+18**, dragonfly **+26**, rare golden bug **+45**. Bees are a trap: eating one costs **−16**, a sting **−12**.
- **Tap a side** to hop that way; **hold** for a bigger hop, with a dotted arc preview.
- **Tap a bug**, or **drag and release**, to shoot the tongue. Arrow keys + Space/X work too.
- The run ends when energy hits zero (the frog flops) or you land in the water (splash).

## Design notes

- Sized for the Charm's full 480×480 squircle display (240×240 canvas at exact 2×), chrome kept clear of the top-center camera.
- The tongue is a verlet rope simulation: gravity sag, elastic stretch, sticky tip, and prey that struggles as it retracts to the mouth.
- Detailed pixel art: squash-and-stretch frog, layered dusk-pond parallax, reeds, reflections and ripples.
- Synth ribbit/thwip/gulp/splash/crickets with a visible **MUTE** button.
