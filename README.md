# Fable of Artesia

A playable demo: Lagoona, the first region, from the coast road to its dragon.

**[Play in the browser](https://zombico.github.io/fable-of-artesia-mojulo-demo/)**

An action adventure in the world of Ceres. Artesia, chief of the royal guard and second in line to the throne, was cast
out by a false prince. She comes home alone with only her sword to free the dragons a wizard has bound. This demo is
her first region, played all the way to its dragon: the coast road in, Lagoona's harbour village, the shore road and the
drowned ruins, the storm reef, and the cave under it to the storm drake's lair. The lagoon town and the reed flats stand
on the horizon.

- A sword hero with a three-cut string, a guard, a dodge roll, a sprint on a stamina bar, and a lock-on.
- A goblin camp on the coast road; a captain in the drowned ruins with a lantern that burns blue.
- Ramba, a fairy who joins her and follows as a light; villagers with their own lines, which change as the story moves.
- A world map with pins and radar: the places ahead named from afar before they are reached.
- Under the reef, a short cave: goblins in its hall, a healing draught in a niche, and the storm drake in its lair.
  Its name is called as she comes in, its health runs along the foot of the screen in three phases, and each blow it
  lands takes a whole heart: drink the draught (X) mid-fight. Bring it down to free the storm shard.
- One journey: walking out of one place loads the next, with no "level complete" between them. The game is complete
  only after the dragon: a short ending, then the end card and the credits.

It opens on a start screen (press any key, then start, levels, options, credits) before any level loads.

Plays on desktop with a keyboard and mouse or a gamepad; the controls are shown in the game.

<sub>Made with [mojulo](https://github.com/zombico/mojulo): 3.2.0 and the unreleased work after it (the
`1203-artesia-v3` branch, 45361dec8).</sub>

---

## Provenance

- game ref: `sk_gyuts0ynug-game`
- manifest sha256/16: `6f2d8200c24501d2`
- levels: 5 minted level worlds (one `recipe/<ref>.json` each)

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

- `assets/` — 61 files, 181 MB
- `recipe/` — 6 files, 514 KB
- `levels/` — 5 files, 80 MB
- `game.html` — 451 KB

### Rebuilding the illustrated menus

The checked-in game runs as a static site. The transparent title, scenery and per-level illustrations are packaged in `assets/ui/`. The mappings in `recipe/ui.json` use paths relative to the exported page. Mana draws the text, controls and progress.

To repaint the current export, run `node build-ui.mjs ../mojulo` from this folder with Mojulo's `1212-astra-recos-mana-ui` branch. The script reads the resolved contracts and media paths from the current `game.html`, checks the flow and rewrites only that page. After a fresh game export, keep the illustration folder and run the script again.

Each destination has a preview and loading image. Edit the English menu names and notes in `recipe/ui.json`. The level lock and completion messages take priority over those notes. The shared Mana layout uses the palette in `assets/ui/menus.css` and the crest in `assets/ui/crest.webp`. The shell applies `assets/ui/hud.css` to same-origin levels as they load. Run the build command after edits to either sheet.
