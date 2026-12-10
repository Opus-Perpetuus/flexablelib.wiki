# Colors

Colour in flexablelib is done by wrapping text in ANSI escape sequences. Escape sequences take **zero terminal columns**, and every width decision goes through the same measuring function, so coloured tables stay aligned (see [Unicode and Widths](Unicode-and-Widths)).

The examples on this page print escape sequences visibly: `show()` replaces the escape character with `␛`.

```python
from flexablelib import Table

def show(text):
    print(text.replace('\x1b', '␛'))
```

## Colour specs

A *spec* is a string (or an int) that every colour option accepts:

| Form | Examples |
| --- | --- |
| named colour | `'red'`, `'green'`, `'bright_blue'`, `'gray'` — `black red green yellow blue magenta cyan white` and their `bright_` versions |
| attribute | `'bold'`, `'dim'`, `'italic'`, `'underline'`, `'blink'`, `'reverse'`, `'hidden'`, `'strike'` |
| 256-colour index | `208` (an int), `'color:208'`, `'208'` |
| hex triple | `'#ff8800'` (true colour) |
| grey level | `'grey23'`, `'gray70'` (nearest xterm grey) |
| combination | `'bold red'`, `'white on blue'`, `'bold underline yellow on black'`, `'on #003366'` |

```python
from flexablelib.colors import parse_spec, colorize

for spec in ['red', 'bold red', 'white on blue', '#ff8800', 'color:208', 'grey50', 'reverse']:
    print('{0:<16} ->'.format(spec), repr(parse_spec(spec)))
show(colorize('hello', 'bold green'))
```

```text
red              -> '\x1b[31m'
bold red         -> '\x1b[1;31m'
white on blue    -> '\x1b[37;44m'
#ff8800          -> '\x1b[38;2;255;136;0m'
color:208        -> '\x1b[38;5;208m'
grey50           -> '\x1b[38;5;244m'
reverse          -> '\x1b[7m'
␛[1;32mhello␛[0m
```

An unknown name raises `flexablelib.colors.ColourError` (a `ValueError`), e.g. `unknown colour: 'default'`. Whitespace of any kind (tabs, newlines) separates the words.

## Where colour goes

| Attribute | Colours |
| --- | --- |
| `header_color` | the header row |
| `border_color` | every border character |
| `title_color`, `footer_color` | the title; the trailing `footer_rows` band |
| `column_colors` | `{header: spec}` |
| `row_colors` | `{row_index: spec}` |
| `cell_colors` | `{(row_index, header_or_position): spec}` |
| `color_rule` | `rule(value, row_index, column_name) -> spec or None` — gets the original value, so comparisons are numeric |
| `zebra` (alias `row_stripe`) | `True`, one spec for odd rows, or `(even_spec, odd_spec)` |

`color_rule` wins over `row_colors` and `column_colors`.

```python
t = Table(rows=[['Ana', 120.5], ['Luis', -30.25], ['Marta', 8]],
          headers=['Name', 'Delta'], style_name='rounded')
t.use_colors = True
t.header_color = 'bold white on blue'
t.border_color = 'dim'
t.color_rule = lambda v, r, c: 'red' if c == 'Delta' and v < 0 else None
t.zebra = ('', 'on #1a1a2e')
show(t.compose())
```

```text
␛[2m╭───────┬────────╮␛[0m
␛[2m│␛[0m␛[1;37;44m Name  ␛[0m␛[2m│␛[0m␛[1;37;44m  Delta ␛[0m␛[2m│␛[0m
␛[2m├───────┼────────┤␛[0m
␛[2m│␛[0m Ana   ␛[2m│␛[0m 120.5  ␛[2m│␛[0m
␛[2m│␛[0m␛[48;2;26;26;46m Luis  ␛[0m␛[2m│␛[0m␛[31m -30.25 ␛[0m␛[2m│␛[0m
␛[2m│␛[0m Marta ␛[2m│␛[0m   8    ␛[2m│␛[0m
␛[2m╰───────┴────────╯␛[0m
```

Alignment is computed on the visible text, so the escapes never shift a column.

## When is colour emitted?

`use_colors` is `True`, `False`, or `None` (automatic, the default). Automatic means:

1. **Never** when `NO_COLOR` is set to a non-empty value (see <https://no-color.org>).
2. When the environment variable `FORCE_COLOR` is set it forces the level: `0` none, `1` the 16 ANSI colours, `2` 256 colours, `3` true colour — even into a pipe. Hex colours and grey levels are mapped to the nearest colour of the lower level.
3. Otherwise **only when standard output is a terminal**.

This errs toward not embedding escape sequences in a file or a log. `compose()` returns a string you may send anywhere, so ask explicitly if you want colour in it:

```python
t = Table(rows=[['a', 1]], headers=['k', 'v'])
t.header_color = 'bold'
print(repr(t.compose().splitlines()[1]))   # automatic: NO_COLOR is set here, no escapes
t.use_colors = True
print(repr(t.compose().splitlines()[1]))   # asked explicitly
```

```text
'| k   v |'
'|\x1b[1m k \x1b[0m \x1b[1m v \x1b[0m|'
```

Helpers for your own code: `flexablelib.colors.supports_color(stream=None)`, `color_depth()` (`'16'`, `'256'` or `'truecolor'`) and `strip_if_unsupported(text, stream=None)`.

## Colour in exports

HTML and Excel exports turn colour specs into CSS and cell fills (`spec_to_css`, `foreground_hex`, `background_hex`): names, 16 base palette indexes, hex values, `bold`, `reverse` (swaps background and text) and integer specs all carry over. Markdown, CSV, RST and the other text exports hold no colour. See [Import and Export](Import-and-Export).

## Colour in cards, grids and widgets

`Card`, `Grid` and the widgets take the same specs (`border_color`, `title_color`, `value_colors`, `color` for a background ...): see [Layout and Grid](Layout-and-Grid).
