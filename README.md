# Blockmatch

A fast, snappy, ad-free Block Blast-style game in a single HTML file — **Blockmatch**.

Dark + neon theme, drag-and-drop, cascading line clears, combo scoring,
and a persistent high score (localStorage). No server, no ads, works offline.

## Play it

- **In a browser:** open `index.html` (double-click it, or serve it).
- **On Android:** install `block-blast-release.apk` (enable "install unknown apps").
  - Note: `block-blast-release.apk` is signed with a **debug keystore** that
    only exists on this build machine. To sign a distribution build, rebuild
    with your own keystore. See `block-blast-apk/` for the project source.
- **On iOS:** open `index.html` in Safari → Share → Add to Home Screen.

## Features

- 8×8 board, 19 standard shapes, simultaneous row + column clears
- Cascading combo multiplier
- Score = lines cleared × 10 × (combo + 1) + cells placed
- Drag with adjustable sensitivity (1:1 horizontal, 2× vertical)
- Floating piece offset (DRAG_LIFT), ghost placement preview
- High score saved to localStorage, share button

## Customisation

All tuning constants are at the top of the `<script>` in `index.html`:

- `BOARD_SIZE` – grid size (default 8)
- `DRAG_LIFT` – px the piece floats above your finger (default 0)
- `DRAG_SENS_X` / `DRAG_SENS_Y` – horizontal/vertical drag multipliers
- `SNAP_RADIUS` – magnetic snap: snap to the nearest *valid* spot within this
  many cells, applied **only on release** (default 0.75; `0` = off)
- `MAX_TRIES` – **fair-deal reroll cap.** Before each new 3-piece set is
  dealt, the game simulates playing all three in order (each piece may clear
  lines that open space for the next) and rerolls until the set is provably
  playable, up to `MAX_TRIES` times. Higher = fairer deals (harder to get a
  dead deal), a few ms extra on near-full boards. Default **25**; **50** =
  extra-generous; **0** = off (deals are pure random, so a bad deal can end
  the game instantly). If the board is genuinely dead it gives up gracefully
  after the cap instead of looping.

## License

Original work. Do whatever you like with it.
