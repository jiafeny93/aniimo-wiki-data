# Aniimo Wiki Data

Open data files for **Aniimo** (NetEase's creature-collecting ARPG, releasing September 16, 2026):
the full type matchup chart, maintained by [aniimo.wiki](https://aniimo.wiki) — an independent,
ad-light fan wiki with guides in English, Chinese, Japanese and Korean.

## Files

- [`data/types.json`](data/types.json) — all 9 elements with aliases and the complete
  effectiveness matrix (19 super-effective / 28 resisted / 34 neutral), sources and caveats included
- [`type-chart.svg`](type-chart.svg) — print-ready chart image, free to embed with attribution
- `data/creatures.json` — creature index (coming at launch; roster is still under NDA-heavy beta)

## Key facts (as of 2026-08-16)

- **9 elements**: Fire, Water, Grass, Lightning, Ice, Earth, Wind, Light, Dark
- **Multipliers**: 1.6× super effective / 0.625× resisted — not Pokémon's 2×/0.5×;
  1.6 and 0.625 are exact reciprocals, same-type hits are resisted, there are no immunities
- **Two naming schemes**: the official wiki now uses Light/Earth/Lightning, while older snapshots
  and community posts say Holy/Rock/Electric — same elements

## Usage

MIT for the compiled data files. Game data © NetEase — this is fan-maintained reference data,
cross-checked against the official wiki. Embedding the SVG is free with a visible
"source: aniimo.wiki" attribution.

## Contribute

Found a wrong matchup? [Check the live chart](https://aniimo.wiki/tier-list/type-chart),
then open an issue or PR — data updates land on aniimo.wiki within a day.
