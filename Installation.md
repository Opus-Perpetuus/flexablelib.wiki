# Installation

flexablelib needs **Python 3.8 or newer** (tested on 3.8 – 3.14).

```bash
pip install flexablelib
```

That installs the core: tables, cards, grids and widgets, with **no dependencies**. Everything else is an *extra*.

## Extras

| Extra | Installs | What you get |
| --- | --- | --- |
| `tui` | `flexablelib-tui` | `App` (focus, key bindings, dialogs, notifications, ticks, resize), keyboard input on Linux, macOS and Windows, `ScrollView`, `Live`. Pure Python. |
| `components` | `flexablelib-components` + `flexablelib-tui` | the 85 components, including `Image` (PNG, GIF, BMP, PPM decoded without dependencies). Pure Python. |
| `images` | Pillow + `flexablelib-components` | JPEG, WebP, TIFF, ICO and every other Pillow format; faster decoding. |
| `svg` | cairosvg | SVG pictures (needs the cairo system library; `rsvg-convert` also works). |
| `speed` | `flexablelib-speedups` | C code for interface frames and pictures. |
| `pandas`, `excel`, `html` | pandas, openpyxl, lxml | readers and writers (`from_pandas`, `from_excel`/`to_excel`, HTML). |
| `all` | all of the above except `svg` | |

```bash
pip install "flexablelib[tui]"
pip install "flexablelib[components,speed]"
pip install "flexablelib[images]"
pip install "flexablelib[all]"
```

Quote the brackets in zsh and any shell that expands them.

## The C code

There are two optional C modules and both fall back to Python, with byte-identical results:

| Module | Ships in | Speeds up |
| --- | --- | --- |
| `flexablelib._speedups` | the `flexablelib` wheels | text measurement for tables: `visible_width`, `strip_ansi`, `pad_to_width`, `widths_of` |
| `flexablelib_speedups._frames` | `flexablelib-speedups` (`[speed]`) | interface frames: cutting and padding lines, border junctions, frame diffs, ASCII fold, pictures |

### Prebuilt wheels

`flexablelib` and `flexablelib-speedups` ship binary wheels for CPython 3.8 – 3.14 on:

| Platform | Wheel tag |
| --- | --- |
| Linux x86_64 (glibc) | `manylinux_2_17_x86_64` |
| Linux x86_64 (musl / Alpine) | `musllinux_1_2_x86_64` |
| Linux aarch64 (glibc) | `manylinux_2_17_aarch64` |
| Linux aarch64 (musl / Alpine) | `musllinux_1_2_aarch64` |
| Windows x64 | `win_amd64` |
| macOS Apple silicon | `macosx_11_0_arm64` |
| macOS Intel | `macosx_10_9_x86_64` (10.13 for 3.12–3.13, 10.15 for 3.14) |

`flexablelib-tui` and `flexablelib-components` are pure Python (`py3-none-any`). On any other platform pip builds from the source distribution, and **without a compiler everything still works in pure Python** — installation never fails for want of a compiler.

### Building from source

```bash
git clone https://github.com/Opus-Perpetuus/flexablelib
cd flexablelib
pip install -e .                 # core, builds its C extension when it can
pip install ./packages/tui ./packages/components ./packages/speedups
```

## Check what is active

```python
from flexablelib.fast import implementation   # text measurement
from flexablelib import _frames                # interface frames

print(implementation())   # 'C extension' or 'pure Python'
print(_frames.BACKEND)    # 'c' or 'python'
```

```text
C extension
c
```

`_frames.BACKEND` is `'c'` only when `flexablelib-speedups` is installed. To force Python: `FLEXABLELIB_FRAMES=python` (frames) and `FLEXABLELIB_IMAGES=python` (pictures). See [Performance and C Backend](Performance-and-C-Backend).

## Without the extras

`from flexablelib import ProgressBar, Screen, Live, ...` keeps working on a bare install: flexablelib carries a frozen copy of the 3.2.0 widgets and warns once (`DeprecationWarning`) that they now live in `flexablelib[tui]`. `App`, `Component`, `ScrollView` and the other `flexablelib-tui` names raise an `ImportError` that names the extra to install.

## Windows

Box-drawing styles need a UTF-8 console: run `chcp 65001` and set `PYTHONUTF8=1` (PowerShell: `$env:PYTHONUTF8=1`). Windows Terminal is usually UTF-8 already. ASCII styles (`ascii_rows`, `psql`, `markdown`, ...) work on any code page. The terminal packages enable virtual-terminal output on Windows consoles themselves.

## Upgrading and uninstalling

```bash
pip install --upgrade "flexablelib[all]"
pip uninstall flexablelib flexablelib-tui flexablelib-components flexablelib-speedups
```

The four distributions share one version number; upgrade them together (`flexablelib[all]` does it).
