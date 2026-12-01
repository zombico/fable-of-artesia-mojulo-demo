# Fable of Artesia · Level 1: Lagoona

**[Play in the browser](https://zombico.github.io/fable-of-artesia-mojulo-demo/)**

An action adventure in the world of Ceres. Artesia, chief of the royal guard and second in line to the throne, is cast
out by a false prince and rides home to free the dragons a wizard has bound. This is its first region: the coast road
in, Lagoona's harbour village, the shore road and the drowned ruins, the dune plains and the reed flats, the lagoon
town, and the storm drake's reef.

- A sword and shield hero with a three-cut string, a guard, a dodge and a lock-on; Seimos, her horse, on the plains.
- Towns of named people with their own lines, which change once the drake is freed; a world map with pins and radar.
- Two fairy companions who follow as lights.
- A wardrobe of cosmetic outfits for Artesia, chosen between levels from the level list. The Parade Dress is worn from
  the start; Lagoona's Tidewalker once the storm shard is carried.

Plays on desktop with a keyboard and mouse or a gamepad; the controls are shown in the game.

<sub>Made with [mojulo](https://github.com/zombico/mojulo): 3.2.0 and the unreleased work after it (the 1129 release
candidate).</sub>

---

## Provenance

- game ref: `artesia-level-1`
- manifest sha256/16: `f9b3efb05a4c36ad`
- levels: 7 minted level worlds (one `recipe/<ref>.json` each)

## How to play

Serve this folder with any static server and open `game.html`:

```bash
npx serve .        # or: python3 -m http.server
```

GitHub Pages works as-is (the folder has zero EXTERNAL dependencies — no CDN).
Level pages fetch the shared rigged-figure bank from `assets/figures/` within
this folder (hoisted out of each page so no file tops static hosts' size
limits, and the browser caches the suits across levels) — so the folder needs
an HTTP server; opening `game.html` via `file://` will not load levels.

World geometry is likewise hoisted into shared `assets/geometry/` files (levels
that play on the same map fetch its terrain once and the browser caches it).

## How to re-mint

On any host running mojulo, the recipes under `recipe/` reproduce this artifact:
each `recipe/<ref>.json` is a world manifest (`compose_world` + its `game:`
channel mints the level), and `recipe/game.json` is the game manifest
(`create_game` promotes the levels back into this shell). Same recipes → the
same game, byte-for-byte where it matters.

## Files

- `game.html` — 432 KB
- `recipe/` — 8 files, 295 KB
- `assets/` — 54 files, 219 MB
- `levels/` — 7 files, 24 MB
