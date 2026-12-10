# Performance and C Backend

flexablelib has two **optional** C modules. Both are optional at install time and at run time, and results are **byte-for-byte identical with and without them**.

| Module | Package | What it speeds up |
| --- | --- | --- |
| `flexablelib._speedups` | `flexablelib` (inside the wheels) | text measurement for tables: `visible_width`, `strip_ansi`, `pad_to_width`, `widths_of` |
| `flexablelib_speedups._frames` | `flexablelib-speedups` (`pip install "flexablelib[speed]"`) | interface frames: `fit_line` / `fit_lines`, `slice_columns`, `truncate`, `border_grid`, `changed_lines` / `render_diff`, `ascii_fold`, `extract_marks`, and the picture primitives (resize, quantize, sixel, blocks) |

`flexablelib._frames` is the front door: grids, cards, widgets, the `App`, `Live` and every component call it. With `flexablelib-speedups` installed it binds the C functions; otherwise the Python ones (which still use the core C measurement when the core wheel has it).

## Which backend is active?

```python
from flexablelib.fast import implementation
from flexablelib import _frames

print(implementation())     # text measurement: 'C extension' or 'pure Python'
print(_frames.BACKEND)      # frames: 'c' or 'python'
```

```text
C extension
c
```

Switch at run time or from the environment:

```python
_frames.use('python')       # 'c', 'python' or 'auto'
print(_frames.BACKEND)
_frames.use('auto')
print(_frames.BACKEND)
```

```text
python
c
```

| Environment | Effect |
| --- | --- |
| `FLEXABLELIB_FRAMES=python` | start on the Python frame code |
| `FLEXABLELIB_IMAGES=python` | Python picture code (`flexablelib._images.BACKEND`) |
| `FLEXABLELIB_CORE_ONLY=1` | behave as if no optional package were installed (used by the test suite) |

## Same results

```python
from flexablelib import text_width
from flexablelib.fast import visible_width

sample = '日本語 \x1b[31mred\x1b[0m e\u0301 👍'
print(visible_width(sample), text_width.visible_width(sample))   # C-or-Python vs the reference
print(_frames.fit_line('日本語abc', 7))
```

```text
15 15
日本語a
```

`text_width.py` holds the reference (pure Python) behaviour; the C code must agree with it exactly. The repository's tests run every frame primitive in both backends on fixed cases (wide CJK, emoji with variation selectors, combining marks, ANSI colour and OSC 8 links, tabs and control characters, widths 0 and 1) and on thousands of random strings, and require identical output. The whole suite also runs with `FLEXABLELIB_FRAMES=python`, with no optional packages, and with both C modules, on Linux, Windows and macOS in CI.

## Tables

One job measured: turning tabular data already in memory into a formatted string. Best of 5 runs, same data for every library; machine: 8-vCPU Intel Xeon (cloud VM), Linux, CPython 3.13.5 (details and reproduction in [`docs/BENCHMARKS.md`](https://github.com/Opus-Perpetuus/flexablelib/blob/main/docs/BENCHMARKS.md)).

| Library (milliseconds, lower is better) | 100 × 4 | 2,000 × 4 | 10,000 × 6 |
| --- | ---: | ---: | ---: |
| pandas `DataFrame.to_string()` | 0.8 | 9.8 | 84.5 |
| **flexablelib (C extension)** | **1.0** | **18.2** | **156.6** |
| **flexablelib (pure Python)** | 1.1 | 19.8 | 172.3 |
| prettytable | 1.1 | 20.6 | 155.5 |
| tabulate (`grid`) | 1.5 | 29.3 | 206.1 |
| rich `Table` (no colour) | 17.8 | 370.7 | 2,843.7 |

flexablelib and prettytable are effectively tied; flexablelib is about 1.3× faster than tabulate and 15–20× faster than rich's table renderer (which does much more per cell: markup parsing, styled segments, a generic layout engine). Numbers are from an earlier release (2.0.17) and vary by machine, so measure on yours:

```bash
pip install tabulate prettytable rich pandas
python tools/benchmark.py            # C extension
python tools/benchmark.py --pure     # pure-Python fallback
```

## Terminal frames

Every frame of an interface is re-laid out and diffed against the previous one; only changed lines are written. `[speed]` moves the per-line work to C. Milliseconds per complete frame (re-layout, redraw and diff), best of three runs of 40 frames, 3.3.0 on the machine above:

| Demo and size | No C | Core C measurement | + C frames | Speed-up |
| --- | ---: | ---: | ---: | ---: |
| `examples/dashboard.py` 80×24 | 5.32 | 3.52 | **3.20** | 1.7× |
| `examples/dashboard.py` 300×80 | 13.42 | 6.43 | **3.83** | 3.5× |
| `examples/admin.py` 80×24 | 2.79 | 0.55 | **0.34** (2,930 fps) | 8.2× |
| `examples/admin.py` 160×48 | 6.37 | 0.82 | **0.47** (2,127 fps) | 13.5× |
| `examples/admin.py` 300×80 | 12.96 | 1.16 | **0.74** | 17.5× |

Reproduce: `python tools/bench_frames.py [--demo ...] [--pure] [--json out.json]`.

## Pictures

| Operation | Python | C | Speed-up |
| --- | ---: | ---: | ---: |
| resize 640×400 → 320×200 | 78.4 ms | 0.93 ms | 84× |
| quantize 320×200, 255 colours | 454.5 ms | 15.60 ms | 29× |
| sixel encode 320×200 | 113.0 ms | 2.60 ms | 43× |
| half blocks 80×24 (truecolor) | 2.7 ms | 0.56 ms | 5× |
| braille 80×24 (mono) | 7.1 ms | 0.08 ms | 87× |

`python tools/bench_images.py` reproduces it.

## Tips for big tables

- Prefer one `Table(rows=...)` over thousands of `add_row` calls.
- For very large or endless data use [`stream`](Tables-and-Columns#streaming) or [`paginate`](Tables-and-Columns#pagination): they never build the whole picture at once.
- `max_width` plus `overflow='ellipsis'` is cheaper than wrapping when you only need a glance.
- Colour adds a little work per cell; `use_colors=False` skips it entirely.
- In an `App`, install `flexablelib[speed]`: it is the difference between 6 ms and 0.5 ms per full-screen frame at 160×48.

## Building from source

`flexablelib-speedups` is a plain C extension with no dependencies:

```bash
pip install ./packages/speedups                        # from a checkout
cd packages/speedups && python setup.py build_ext --inplace
```

Without a compiler the install succeeds without the C module and flexablelib uses its Python frame code.
