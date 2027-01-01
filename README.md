# GULP

![GULP banner](assets/banner.svg)

A breath-powered arcade game. You are a diver.

- **Hold** to breathe in. Gold and sea creatures chase you. Drag to steer.
- **Let go** to blow out. Everything near you gets blasted away. A bigger breath makes a bigger blast.
- **Greed** pays. Each coin in one breath is worth one more than the last, and the combo multiplier grows.
- **Don't hold too long.** You'll cough, and a cough leaves you nearly defenseless.

## The world

| | |
|:--:|:--:|
| ![Gold coin](assets/gold-coin.svg) | ![Rare gem](assets/rare-gem.svg) |
| **Gold** worth more the longer the breath | **Rare gems** only pulled by a big breath |
| ![Sea urchin](assets/sea-urchin.svg) | ![Barb fish](assets/barb-fish.svg) |
| **Sea urchins** that come back after a blast | **Barb fish** that dart in from the walls |

## 100 stages

Stages sit on a path through four depth bands:

- **Shallows** (1–25)
- **Reef** (26–60)
- **Trench** (61–85)
- **Abyss** (86–100)

The deeper you go, the faster and more crowded the sea becomes.

## Play

Open `index.html` in any modern browser. No install, no build step.

Progress and sound settings are saved in your browser.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Breathe in | Press and hold | Hold Space |
| Steer | Move the pointer | — |
| Blow out | Release | Release Space |

## Files

- `index.html` — the whole game: graphics, sound, and stage logic in one file.
- `assets/` — the artwork used in this README.
