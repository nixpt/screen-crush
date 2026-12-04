# screen

Terminal control and a frame buffer for Crush games, with **zero capabilities**:
every function returns a string, and the caller decides when to write it.

```crush
import screen { alt_screen, render, render_diff, buffer, box, text, fg, bold, with_style, hide_cursor, show_cursor }

fn main() {
    io.write(alt_screen(true))
    io.write(hide_cursor())
    let frame = buffer(20, 6, " ")
    box(frame, 0, 0, 20, 6, fg("blue"))
    text(frame, 2, 2, "score 12", with_style([bold(), fg("bright_green")]))
    io.write(screen.home())
    io.write(render_diff(screen.buffer(20, 6, " "), frame))
    io.write(show_cursor())
    io.write(alt_screen(false))
}
```

## Escapes

`clear()`, `home()`, `move(row, col)` (1-based), `hide_cursor()`,
`show_cursor()`, `alt_screen(on)`, `reset()`, `sgr(params)`.

## Styles

Styles are **SGR parameter strings**, not sequences: `""` is plain, `"1"` is
bold, `"31"` is red, `"38;5;200"` is a 256-colour foreground. The buffer stores
the parameter string per cell, and rendering wraps it in `ESC[…m` only when it
changes.

- `fg(name)` / `bg(name)` for the sixteen named colours (`black` … `white`,
  `bright_black` … `bright_white`, plus `grey`/`gray`), or `fg(200)` /
  `bg(17)` for a 0–255 index.
- `bold()`, `dim()`, `reverse()`.
- `with_style([bold(), fg("red")])` → `"1;31"` (empty parts drop out).

An unknown colour name returns `""`, so a typo is plain text rather than a
crash.

## Frame buffer

- `buffer(w, h, glyph)` — a `w × h` grid of `{"g": glyph, "s": style}` cells,
  row-major. `copy(buf)` for a snapshot.
- `put(buf, x, y, glyph, style)` — one character. Writes outside the buffer and
  empty glyphs are ignored, never an error.
- `text(buf, x, y, s, style)` — a run of characters, clipped at the edge.
- `fill(buf, x, y, w, h, glyph, style)`.
- `rect(buf, x, y, w, h, style)` — `+---+` / `|`; `box(…)` — `┌─┐` / `│` / `└─┘`.
- `line(s, style)` — a one-row frame sized to the text.

Each cell holds one **whole character**. Box-drawing glyphs are multi-byte in
UTF-8, and `str.substring` slices bytes, so nothing here ever slices a string:
`put` takes the first character with `str.char_at` and `text` splits the run
with `str.split(s, "")`.

## Rendering

- `render(buf)` — a whole frame: home, the rows, a closing reset.
- `render_diff(prev, next)` — only the escapes for cells that changed: a cursor
  move per changed cell, one SGR change when the style changes, and a closing
  reset. If the size changed it falls back to `render(next)`.
- `render_plain(buf)` — glyphs and newlines, no escapes at all. Every row,
  including the last, ends with `\n`.

The diff is proven, not assumed: `tests/test_screen.crush` holds a small ANSI
interpreter, applies `render_diff(prev, next)` to a virtual terminal showing
`prev`, and asserts the result is `next` — on hand-picked frames and on twelve
seeded random frames, plus every single-cell change of a 5×3 frame.

## What this is not

- No input: single-key, raw mode and non-blocking reads do not exist in Crush
  yet (crush-ast#636). A game reads lines or plays itself.
- No terminal size query: draw into a buffer you sized yourself.
- No `io.flush`: write the whole frame (or diff) in one `io.write`.
- **stdout buffering.** `crush-pkg run` does not flush stdout until a newline
  or program exit (crush-ast `crates/crush-pkg/src/runners.rs`), so a frame
  written with `io.write` can sit in the buffer while `time.sleep` runs. A
  plain frame ends in a newline and flushes; a frame of cursor moves does not
  (a trailing newline would scroll the terminal). Until the runtime grows a
  flush (crush-ast#636), run animated games with `crush run -L <src dirs>`, or
  append a newline when the target is a pipe.
- No colour negotiation: `NO_COLOR` and the palette belong to the caller; pass
  `""` as the style when colour is off.

## Tests

```sh
./run-tests.sh
```

It audits the capsule's capabilities (`crush-pkg check` proves zero), runs the
suite with crush-test v0.1.1 under the default step quota, and re-checks the
package.

MIT or Apache-2.0, at your option.
