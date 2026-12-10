# Images

`flexablelib-components` 3.5.0 added `Image`, `ImageViewer` and picture support in `FilePreview`. Every terminal gets the best picture it can show, decided automatically. When a terminal cannot show pictures at all, a link opens the file in the browser; when there is no browser either, a warning says so instead of trying to open anything.

```bash
pip install "flexablelib[components]"   # PNG, GIF, BMP, PPM without Pillow
pip install "flexablelib[images]"       # + Pillow: JPEG, WebP, TIFF, ICO ...
```

The examples on this page create a small PNG with the standard library, so they run anywhere:

```python
import struct, zlib
import flexablelib_components as C
from flexablelib import Card

def make_png(path, w=64, h=32):
    raw = b''.join(b'\0' + b''.join(bytes((255 * x // w, 255 * y // h, 128)) for x in range(w))
                   for y in range(h))
    def chunk(tag, data):
        body = tag + data
        return struct.pack('>I', len(data)) + body + struct.pack('>I', zlib.crc32(body))
    with open(path, 'wb') as f:
        f.write(b'\x89PNG\r\n\x1a\n' + chunk(b'IHDR', struct.pack('>IIBBBBB', w, h, 8, 2, 0, 0, 0))
                + chunk(b'IDAT', zlib.compress(raw)) + chunk(b'IEND', b''))

make_png('gradient.png')
```

```python
image = C.Image('gradient.png', alt='A colour gradient', width=24, height=6)
print(image.render(width=30))
print(image.used_method)          # what the last render used
```

```text
⠁⠄⠁⠄⠁⠄⠁⠄⠁⠅⠅⠅⠅⠅⠅⠅⠕⢅⠕⢅⠕⢅⠕⢅      
⠁⠅⠅⠅⠅⠅⠅⠅⠅⠅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⢕⢕⢕⢕      
⠕⠅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕      
⠕⢅⠕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢝⢕⢝⢵⢝⢵⢝⢵⢝⢵      
⢕⢕⢕⢕⢕⢕⢕⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢽⢽⢽⢽⢽⢽⢽      
⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢽⢽⢽⢽⢽⢽⢽⢽⢿⣽⢿⣽⢿⣽      
braille
```

(The output above is the mono braille fallback, because these examples run with `NO_COLOR`. In a modern terminal you get real pixels.)

## The fallback chain

| Order | Method | Terminals |
| ---: | --- | --- |
| 1 | **kitty graphics protocol** | kitty, Ghostty, WezTerm, Warp. With Unicode placeholders (kitty 0.28+, Ghostty, tmux) the picture is text: it scrolls, sits inside layouts and passes through tmux (`set -g allow-passthrough on`). |
| 2 | **iTerm2 inline images** (OSC 1337) | iTerm2, WezTerm, VS Code (`terminal.integrated.enableImages`), Konsole, mintty, rio |
| 3 | **sixel** | xterm (`-ti vt340`), foot, mlterm, contour, Windows Terminal 1.22+, Konsole, tmux 3.4+ built with sixel |
| 4 | **Unicode blocks** | any terminal with Unicode: `half` (▀), `quadrant`, `sextant`, `braille` |
| 5 | **ASCII** | anything: a luminance ramp, coloured when colour is on |
| 6 | **Link** (OSC 8) | a terminal that cannot show the picture, when a browser can open it |
| 7 | **Warning** | no browser and no display (SSH sessions, containers, CI): nothing is started |

The link and the warning are also used when the picture cannot be decoded or does not fit.

## Forcing a method

`Image(method=...)`, or the environment variable `FLEXABLELIB_IMAGE` with one of `kitty | iterm | sixel | blocks | half | quadrant | sextant | braille | ascii | link | none`. `none` shows only the alternative text in brackets. `FLEXABLELIB_NO_BROWSER=1` says there is no browser (the warning instead of the link).

```python
for method in ('half', 'quadrant', 'braille', 'ascii', 'none'):
    print(method)
    print(C.Image('gradient.png', alt='gradient', width=20, height=4, method=method).render(width=20))
```

```text
half
                    
             ▄▄▄▄█  
     ▄▄▄▄█████████  
  ████████████████  
quadrant
  ▘ ▘ ▘▘▘▘▚▘▚▘▚▘▚▚  
  ▘▘▘▚▘▚▘▚▘▚▚▚▚▚▚▚  
  ▚▚▚▚▚▚▚▚▜▚▜▚▜▚▜▜  
  ▚▚▚▚▚▜▚▜▚▜▚▜▜▜▜█  
braille
  ⠁⠄⠁⠄⠁⠅⠅⠅⠅⢅⠕⢅⠕⢅⠕⢅  
  ⠅⢅⠕⢅⠕⢅⠕⢅⢕⢕⢕⢕⢕⢕⢕⢕  
  ⢕⢕⢕⢕⢕⢕⢕⢕⢕⢵⢝⢵⢝⢵⢝⢵  
  ⢕⢵⢝⢵⢝⢵⢝⢵⢽⢽⢽⢽⢽⣽⢿⣽  
ascii
  .....:::::-----=  
  ::-----======+++  
  =====+++++******  
  +++*****#####%%%  
none
[gradient]          
```

## Detection

`flexablelib_tui.detect_graphics()` returns a cached `GraphicsInfo` with `summary()` (what was found) and `best()` (the method that would be used). Detection reads the environment (`TERM`, `TERM_PROGRAM`, `KITTY_WINDOW_ID`, `WEZTERM_PANE`, `KONSOLE_VERSION`, `WT_SESSION`, `TMUX` ...) and, only when both standard streams are terminals and once per process (0.3 s limit), asks the terminal (kitty query, cell size, sixel registers, DA1). It never asks under `TERM=dumb`, the Linux console or Terminal.app.

```python
from flexablelib_tui import detect_graphics

for line in detect_graphics().summary():
    print(line)
```

```text
Terminal: xterm-256color
kitty graphics: ?
  marcadores Unicode: ?
iTerm2 inline: ?
sixel: ?
Celda (px): 10×20 (supuesto)
Colores: none
Unicode: sí
tmux: ?
Método: text
```

## `Image`

```python
C.Image(source, alt=None, width=None, height=None, fit='contain', method=None, blocks=None,
        align='center', background=None, upscale=True, animate=False, caption=False,
        cell_size=None, focusable=False, on_open=None, headers=None)
```

| Parameter | Meaning |
| --- | --- |
| `source` | path, `file://` or `http(s)://` URL (5 s timeout, 64 MB cap), bytes, a file object, a Pillow image or a `Bitmap` |
| `alt` | the text alternative (screen readers, linear mode, `TERM=dumb`, captions); the accessibility audit reports images without it |
| `width`, `height` | maximum size in cells (default: what the layout offers) |
| `fit` | `contain`, `cover` (fills, cropped), `fill` (stretched), `none` (pixels 1:1) |
| `blocks` | which block set `method='blocks'` uses (default `half`) |
| `align` | `center`, `left`, `right` |
| `background` | colour behind transparent pixels |
| `upscale` | `False` never enlarges small pictures |
| `animate` | animated GIF/WebP in `Live`/`App` |
| `caption` | `True` adds the alternative text (or file name) below, as a link |
| `focusable`, `on_open` | Enter, `o` or a click open the picture in the browser (or call `on_open(image)`) |
| `headers` | a dict sent with an `http(s)` download, e.g. for pictures behind a login. `Authorization`, `Proxy-Authorization` and `Cookie` are not forwarded on redirects, and no header value appears in errors or screen-reader text |

`ImageViewer(images)` shows one image at a time (Left/Right change image, `f` cycles the fit, Enter opens it). `FilePreview` draws image files and the first page of PDFs and SVGs.

```python
print(C.ImageViewer(['gradient.png']).render(width=36))
```

```text
⠁ ⠁⠄⠁⠄⠁⠄⠁⠄⠁⠄⠁⠅⠁⠅⠁⠅⠅⠅⠅⠅⠅⠅⠅⠅⠕⠅⠕⠅⠕⢅⠕⢅⠕⢅
⠁⠄⠁⠄⠁⠄⠁⠅⠁⠅⠅⠅⠅⠅⠅⠅⠅⠅⠕⠅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⠕⢕
⠁⠅⠅⠅⠅⠅⠅⠅⠅⠅⠕⠅⠕⠅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⠕⢕⠕⢕⢕⢕⢕⢕⢕⢕
⠅⠅⠅⠅⠕⠅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⠕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕
⠕⢅⠕⢅⠕⢅⠕⢅⠕⢅⠕⢕⠕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢝⢕⢝⢕⢝⢵⢝⢵⢝⢵
⠕⢅⠕⢕⠕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢝⢕⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢽
⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢕⢝⢕⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢽⢝⢽⢝⢽⢽⢽⢽⢽⢽⢽
⢕⢕⢕⢕⢝⢕⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢽⢝⢽⢽⢽⢽⢽⢽⢽⢽⢽⢽⢽⢿⢽⢿⣽
⢝⢵⢝⢵⢝⢵⢝⢵⢝⢵⢝⢽⢝⢽⢽⢽⢽⢽⢽⢽⢽⢽⢽⢽⢿⢽⢿⢽⢿⣽⢿⣽⢿⣽⢿⣽
  ◀ gradient.png · 1/1 · contain ▶  
```

## Inside layouts, Live and App

A picture inside a frame is blank cells plus an invisible zero-width mark. Widths, padding, borders and the frame diff treat it as text; the mark becomes the kitty, iTerm2 or sixel sequence only when the frame is written (`str(card)`, `print(grid)`, `Live`, `App`).

```python
card = Card('Photo', body=C.Image('gradient.png', alt='gradient', width=16, height=4, method='half'))
print(card)
```

```text
╭─ Photo ──────────╮
│                  │
│            ▄▄▄▄█ │
│    ▄▄▄▄█████████ │
│ ████████████████ │
╰──────────────────╯
```

## Formats

| Format | Without Pillow | With Pillow (`[images]`) |
| --- | --- | --- |
| PNG (all colour types and depths, transparency, interlaced) | yes | yes |
| GIF (frames, transparency, interlaced) | yes | yes |
| BMP (1–32 bit; RLE needs Pillow) | yes | yes |
| PPM / PGM / PBM | yes | yes |
| JPEG, WebP, TIFF, ICO | no — link or warning that says which extra to install | yes |
| SVG | `rsvg-convert` if installed | also `cairosvg` (`[svg]`) |
| PDF (first page) | `pdftoppm` (poppler) if installed | also PyMuPDF if installed |

`FLEXABLELIB_NO_PILLOW=1` ignores Pillow.

## Speed

Resizing, colour quantization, the sixel encoder and the block/braille conversion run in C with `flexablelib[speed]` (84× faster resize, 43× faster sixel, 87× faster braille on the maintainer's benchmark), with pure-Python fallbacks that give identical bytes. `FLEXABLELIB_IMAGES=python` switches the C code off. See [Performance and C Backend](Performance-and-C-Backend).

## Accessibility

- Screen-reader mode and `TERM=dumb`: the alternative text, never escape sequences (`Imagen: Silla de madera (foto.png)` in the default language).
- Without colour, Unicode pictures switch to mono braille and pixel pictures are sent in grey.
- ASCII mode: ASCII art; `->` marks the link and `!` the warning.
- `reduced_motion`: animated pictures show their first frame.
- `accessibility.audit` reports `no alt text` for an `Image` without `alt`.

## Limitations

- Terminals without any image protocol get blocks or ASCII: recognisable, not photographic.
- Under tmux, kitty pictures need `allow-passthrough on` and a kitty or Ghostty client; iTerm2 images are not passed through; GNU screen gets text modes.
- Sixel palettes have at most 255 colours, so gradients band slightly.
- Animation needs `animate=True` and an app that redraws (ticks).
