# Solitaire

A pixel-art Klondike Solitaire card game made for the Meta Muse Charm.

Open `index.html` in a browser, or run it as a Muse space on the Charm. The game is a single self-contained HTML file — no build step, no dependencies beyond the pixel fonts it loads. It also scales to phone and desktop.

## How to play

- Classic Klondike: build the four foundations up by suit from Ace to King, and build tableau columns down in alternating colours.
- **Tap** a card, then tap its destination — or **drag** cards and stacks.
- **Double-tap** a card to send it to a foundation.
- Draw-1 stock with reshuffle when it runs out. Exposed tableau cards flip automatically.
- Score, moves, and timer are tracked. Unlimited **UNDO**, **HINT** for a suggested move, **NEW** for a fresh deal, and an **AUTO** finish button appears when the endgame is all face-up.
- Synth sound effects with a visible **MUTE** button in the bottom bar.
- Win screen with confetti when all four foundations are complete.

## Design notes

- Sized for the Charm's full 480×480 squircle display: green felt table, chunky pixel-cornered cards with red diamond-lattice backs, and crowned face cards.
- Minimal bottom bar (UNDO / HINT / NEW / MUTE) kept clear of the rounded corners and the top-center camera.
- Fitting seven tableau columns means the outer columns sit close to the left and right edges — that's the trade-off for readable cards on a small screen.
