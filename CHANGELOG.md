# Changelog

## [0.1.0] — 2026-12-03

First release: terminal control strings and a frame buffer, zero capabilities.

- Escapes: clear, home, cursor moves (1-based), hide/show cursor, alternate
  screen, reset, and `sgr()` for any parameter string.
- Styles as SGR parameter strings: the sixteen named colours, 0–255 colour
  indexes, bold/dim/reverse, and `with_style()` to compose them.
- Frame buffer of styled cells: `buffer`, `copy`, `put`, `text`, `fill`,
  `rect` (ASCII), `box` (box-drawing), `line`. Writes clip at the edges and
  never throw; every cell holds one whole character, so multi-byte glyphs are
  safe.
- `render` (full frame), `render_diff` (changed cells only) and `render_plain`
  (no escapes).
- 19 tests, including a virtual-terminal ANSI interpreter that proves
  `render_diff(prev, next)` turns a screen showing `prev` into exactly `next`,
  on seeded random frames and on every single-cell change.
