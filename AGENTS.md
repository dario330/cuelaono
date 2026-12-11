# AGENTS.md

Single-page game. No package manager, build, test, lint, or CI: open `index.html` directly. Do not add tooling or dependencies unless asked.

## Deliverable

- `index.html` at repo root with all CSS/JS inline. No external images, fonts, or scripts.
- Mobile-first and Spanish.
- Black background, white buttons; green = correct, red = wrong.

## Game rules

- Start screen: 1 or 2 players.
- 8 claims, always 4 true / 4 false. Shuffle the order at the start of every game and rematch.
- 1P: all 8 claims, score out of 8.
- 2P: alternate claims (4 each), score out of 4, tie possible. Show a handoff screen between turns ("Pásale el móvil al Jugador N") so the next claim is not revealed early.
- After answering: tinted green/red feedback with ✓/✗, the correct answer, and the explanation. Correct option turns green; a wrong pick also turns red. `Siguiente` advances; the last one reads `Ver resultado`.
- Titles by percentage: 100 % "Crack", ≥75 % "Muy bien", ≥50 % "Regular", else "A repasar".

## Content

- `idea.md` is the source of truth for theme, colors, and the 8 claims. Copy claim text and explanations verbatim; never invent or rewrite them.
- Keep exactly 4 true and 4 false; the game logic assumes it.

## Verification

No automated tests. Open `index.html` in a browser and manually test both modes, including the 2-player handoff, feedback, final scores, and rematch.
