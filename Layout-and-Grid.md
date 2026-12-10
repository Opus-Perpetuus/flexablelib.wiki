# Layout and Grid

Cards, grids and responsive tables arrived in 3.1.0; grid tracks, shared borders, sized grids, widgets, `Screen` and `Live` in 3.2.0; pinned cells in 3.3.0. Everything here measures visible terminal columns, so ANSI escapes count zero and emoji and CJK count two.

Every renderable (`Table`, `Card`, `Grid`, the widgets) has `render(width=None)`. `width=None` means the terminal width (`COLUMNS`, then the console size, then 80).

```python
from flexablelib import Table, Card, Grid, GridCell
```

## Card

A `Card` draws one record in a frame, in any of the table styles. The title goes into the top border when the style draws one.

```python
card = Card(
    title='Ana', subtitle='North',
    fields={'Age': 28, 'City': 'Guadalajara'},   # or [(label, value), ...]
    footer='updated today',
    actions=['View'],                            # drawn as [ View ], right-aligned
    style_name='rounded',
)
print(card.render(width=34))
```

```text
╭─ Ana ──────────────────────────╮
│ North                          │
├────────────────────────────────┤
│ Age   28                       │
│ City  Guadalajara              │
├────────────────────────────────┤
│ updated today                  │
│                       [ View ] │
╰────────────────────────────────╯
```

| Option | Meaning |
| --- | --- |
| `title`, `subtitle`, `footer`, `body` | `body` is any renderable (a `Table`, a `Grid`, another `Card`) or text |
| `fields` | dict or list of `(label, value)`; `add_field(label, value)` appends |
| `field_columns` | `1` (label and value per line), `2`+ (tiles with the label above the value) or `'auto'` |
| `field_layout`, `field_gap`, `field_rules` | `'auto'`, `'inline'`, `'stacked'`; space between tiles; rules between field rows |
| `title_position` | `'auto'` (top border when the style has one), `'border'`, `'inside'` |
| `title_align`, `align`, `label_align` | `'l'`, `'c'`, `'r'` |
| `width`, `min_width`, `max_width`, `height`, `padding` | sizes; `render(width)` wins |
| `title_color`, `subtitle_color`, `label_color`, `value_color`, `footer_color`, `value_colors`, `border_color` | colour specs (see [Colors](Colors)) |
| `color` | a background for the whole interior |
| `zebra`, `panel`, `shadow` | same as on `Table` |
| `theme`, `apply_theme(name)` | a [table theme](Styles-and-Themes) |
| `use_colors` | `None` (terminal only, honours `NO_COLOR`/`FORCE_COLOR`), `True`, `False` |

```python
tiles = Card(title='Stats', fields={'Users': 1200, 'Errors': 3, 'Uptime': '99.9%', 'Region': 'MX'},
             field_columns=2, style_name='single')
print(tiles.render(width=34))
```

```text
┌─ Stats ────────────────────────┐
│ Users           Errors         │
│ 1200            3              │
│ Uptime          Region         │
│ 99.9%           MX             │
└────────────────────────────────┘
```

## Responsive tables

`table.render(width)` picks the first of these that fits:

1. `'table'` — as it is.
2. `'hidden'` — columns with a priority above 1 hidden, highest number first (`column_priority = {'Email': 3, 'Region': 2}`), until it fits.
3. `'compact'` — columns squeezed and wrapped (none narrower than `breakpoints['min_column']`, default 8).
4. `'cards'` — one card per row, in a grid of as many columns as fit.

`render_mode(width)` tells which one it would choose. `responsive=True` (also `Table(..., responsive=True)`) makes `print(table)` do the same. `breakpoints={'cards': 60}` (or just `60`) forces cards below 60 columns.

```python
t = Table(rows=[['Ana', 'ana@example.com', 'North', 28], ['Luis', 'luis@example.com', 'South', 31]],
          headers=['Name', 'Email', 'Region', 'Age'], style_name='rounded')
t.column_priority = {'Email': 3, 'Region': 2}
for width in (60, 40, 16):
    print(width, t.render_mode(width))
    print(t.render(width))
t.breakpoints = {'cards': 60}
print(t.render_mode(70), t.render_mode(50))
```

```text
60 table
╭──────┬──────────────────┬────────┬─────╮
│ Name │ Email            │ Region │ Age │
├──────┼──────────────────┼────────┼─────┤
│ Ana  │ ana@example.com  │ North  │  28 │
│ Luis │ luis@example.com │ South  │  31 │
╰──────┴──────────────────┴────────┴─────╯
40 hidden
╭──────┬────────┬─────╮
│ Name │ Region │ Age │
├──────┼────────┼─────┤
│ Ana  │ North  │  28 │
│ Luis │ South  │  31 │
╰──────┴────────┴─────╯
16 hidden
╭──────┬─────╮
│ Name │ Age │
├──────┼─────┤
│ Ana  │  28 │
│ Luis │  31 │
╰──────┴─────╯
table cards
```

`table.to_cards(title_field=None, subtitle_field=None, fields=None, footer_field=None, **card_options)` builds the cards yourself. Cards inherit the style, `border_color`, `header_color` (as title colour), `zebra`, `column_colors`, `panel` and `shadow`; `table.card_options` sets the same keys once. Merged cells are carried into every card they cover.

```python
for card in t.to_cards(title_field='Name', fields=['Email', 'Age'])[:1]:
    print(card)
```

```text
╭─ Ana ──────────────────╮
│ Email  ana@example.com │
│ Age    28              │
╰────────────────────────╯
```

## Grid

A `Grid` places cards, tables, text and other grids in columns that reflow with the width.

```python
cards = [Card(title=n, fields={'Age': a}) for n, a in [('Ana', 28), ('Luis', 31), ('Marta', 45)]]
print(Grid(cards, columns=3, min_width=18).render(width=66))
print(Grid(cards, columns=3, min_width=18).render(width=40))
```

```text
╭─ Ana ────────────╮  ╭─ Luis ───────────╮  ╭─ Marta ──────────╮
│ Age  28          │  │ Age  31          │  │ Age  45          │
╰──────────────────╯  ╰──────────────────╯  ╰──────────────────╯
╭─ Ana ───────────╮  ╭─ Luis ──────────╮
│ Age  28         │  │ Age  31         │
╰─────────────────╯  ╰─────────────────╯

╭─ Marta ─────────╮
│ Age  45         │
╰─────────────────╯
```

`Grid(children, columns='auto', gap=2, row_gap=1, min_width=None, max_width=None, width=None, equal_height=True, align='l', column_widths=None, row_heights=None, height=None, border=None, border_color=None, title_color='bold', padding=None, collapse_below=None, valign='top', use_colors=None, fill_gaps=True)`

- `columns='auto'` fits as many columns of `min_width` as the width allows; an int is the most columns to use.
- Children are rendered at their cell's width: tables respond (and may turn into cards), cards fill the cell, text wraps.
- `equal_height` stretches the cards of one row to the same height.
- `grid.column_count(width)` says how many columns it would use; `grid.add(child, span, **cell_options)` appends.

### Column widths

`column_widths` gives one size per column and sets how many there are:

| Size | Meaning |
| --- | --- |
| `12` | fixed: 12 columns |
| `'auto'` | the natural width of the widest one-column child in that column |
| `'2fr'`, `2.0`, `'2*'` | a share of what is left after fixed, `%` and `auto` columns |
| `'30%'` | a share of the grid's width (minus borders and gaps) |
| `(size, min, max)` | any of the above, bounded: `('1fr', 20, None)`. A minimum below 1 counts as 1. |

`auto` and `%` columns shrink down to their minimum before fractions lose theirs; when even the minimums do not fit the grid stacks every child in one column. A dict picks a layout per width, like CSS breakpoints: the largest key the width reaches wins, and below the smallest key the grid stacks.

```python
cells = ['one', 'two', 'three']
layout = {0: ['1fr'], 40: ['1fr', '1fr'], 60: ['2fr', '1fr', '1fr']}
for width in (30, 50, 70):
    print('--- width', width)
    print(Grid(cells, column_widths=layout, gap=1, row_gap=0).render(width=width))
```

```text
--- width 30
one
two
three
--- width 50
one                       two
three
--- width 70
one                                two               three
```

`collapse_below=N` stacks below `N` columns whatever the layout.

### GridCell

```python
GridCell(child, span=1, align='l', row_span=1, valign=None, title=None, title_align='l',
         color=None, stretch=None, padding=None, hide_below=None, row=None, column=None)
```

| Option | Meaning |
| --- | --- |
| `span`, `row_span` | cover several columns or rows (placement follows CSS sparse auto-placement) |
| `row`, `column` | pin a cell to a zero-based slot; cells that do not fit at a narrow width flow with the others; two cells on one slot raise `ValueError` |
| `valign` | `'top'`, `'middle'`, `'bottom'` for a shorter child |
| `title` | text in the cell's top border (bordered grids) |
| `color` | background of the cell, padding included |
| `stretch` | render the child at the slot's full height |
| `hide_below` | hide the cell when the grid is narrower than N |

### Shared borders

`border='single'` (also `'rounded'`, `'double'`, `'heavy'`, `'ascii'`, `True`) draws one frame around and between all the cells, with the right junctions wherever cells meet, spans included. The border replaces `gap` and `row_gap`; `padding` is the space inside each cell.

```python
from flexablelib import Text, ProgressBar, Sparkline, LogView

grid = Grid([
    GridCell(Text('▸ Summary\n  Sales\n  Settings'), row_span=2, title='Menu'),
    GridCell(ProgressBar(72, label='CPU', thresholds={0.7: 'yellow'}), title='Resources'),
    GridCell(Sparkline([3, 5, 2, 8, 6, 9, 4, 7], label='rps', show_last=True), title='Traffic'),
    GridCell(LogView(['10:00 INFO boot', '10:01 WARN slow']), span=2, title='Events'),
], column_widths=[14, '1fr', '1fr'], border='rounded')
print(grid.render(width=64))
```

```text
╭─ Menu ───────┬─ Resources ───────────┬─ Traffic ─────────────╮
│ ▸ Summary    │ CPU ████████▋░░░  72% │ rps ▂▄▁▇▅█▃▆ 7        │
│   Sales      ├─ Events ──────────────┴───────────────────────┤
│   Settings   │ 10:00 INFO boot                               │
│              │ 10:01 WARN slow                               │
╰──────────────┴───────────────────────────────────────────────╯
```

In a bordered grid, slots no cell covers are closed (`fill_gaps=False` keeps them open).

### Height

`grid.render(width, height)` (or `Grid(height=...)`) makes the grid exactly `height` lines. `row_heights` sizes rows like `column_widths` sizes columns (`int`, `'auto'`, `'Nfr'`, bounds, or a dict per width): fraction rows share the spare lines by weight; when the content is taller they give up lines first, so the frame stays closed.

```python
print(Grid([GridCell(Text('top'), title='A'), GridCell(Text('bottom'), title='B')],
           columns=1, border='single', row_heights=['1fr', '2fr']).render(width=24, height=10))
```

```text
┌─ A ──────────────────┐
│ top                  │
│                      │
├─ B ──────────────────┤
│ bottom               │
│                      │
│                      │
│                      │
│                      │
└──────────────────────┘
```

## Widgets

All in `flexablelib` (and `flexablelib.widgets`). Each has `render(width=None, height=None)`, `natural_width()` and `str()`, so they drop into grids, cards and screens. Since 3.3.0 they live in `flexablelib-tui` and are re-exported by `flexablelib` (a bare install carries a frozen 3.2.0 copy).

| Widget | What it draws | Main options |
| --- | --- | --- |
| `ProgressBar(value, total=100)` | `CPU ███████▋░░░ 64%`, partial cells in eighths | `label`, `value_format` (`'{value}/{total} GB'`, `{percent}`), `thresholds={0.7: 'yellow', 0.9: 'red'}`, `color`, `empty_color`, `fill_char`, `empty_char` |
| `Sparkline(values)` | `▁▂▄▆█▇▅▃` | `low`, `high`, `label`, `show_last`, `value_format`, `chars`, `color` |
| `BarChart(data)` | one labelled bar per value | `sort`, `max`, `show_values`, `value_format`, `color`, `colors={label: spec}` |
| `StatusBar(left, center, right)` | a full-width bar | `color` (default `'black on cyan'`), `padding` |
| `KeyHints({'q': 'Quit'})` | key chips, wrapping onto more lines | `key_color`, `label_color`, `separator`, `align` |
| `LogView(lines)` | the newest lines that fit, levels coloured (`ERROR`, `WARN`, `INFO`, `DEBUG`, `OK`) | `height`, `tail`, `wrap`, `level_colors`, `max_lines`, `append(line)` |
| `Text(text)` | wrapped (or cut) text | `align`, `color`, `wrap` |
| `Rule(title)` | `──── Sales ────` | `char`, `align`, `color`, `title_color` |

```python
from flexablelib import BarChart, StatusBar, KeyHints, Rule

print(ProgressBar(30, label='disk', value_format='{value}/{total} GB').render(width=40))
print(BarChart({'north': 3, 'south': 7, 'east': 5}, show_values=True).render(width=30))
print(Rule('Sales').render(width=30))
print(StatusBar('App', 'center', '10:01').render(width=30))
print(KeyHints({'q': 'Quit', 'F5': 'Refresh'}).render(width=30))
```

```text
disk ██████▎░░░░░░░░░░░░░░ 30.0/100.0 GB
north █████████▍             3
south ██████████████████████ 7
east  ███████████████▊       5
─────────── Sales ────────────
 App        center      10:01 
 q  Quit   F5  Refresh        
```

## Screen and Live

`Screen` pins a header to the top and a footer to the bottom and gives the body every line in between; taller content is cut so the footer never scrolls away.

```python
from flexablelib import Screen

screen = Screen(body=grid, header=StatusBar('Dashboard', right='10:01'),
                footer=KeyHints({'q': 'Quit', 'F5': 'Refresh'}))
print(screen.render(width=64, height=14))
```

```text
 Dashboard                                                10:01 
╭─ Menu ───────┬─ Resources ───────────┬─ Traffic ─────────────╮
│ ▸ Summary    │ CPU ████████▋░░░  72% │ rps ▂▄▁▇▅█▃▆ 7        │
│   Sales      ├─ Events ──────────────┴───────────────────────┤
│   Settings   │ 10:00 INFO boot                               │
│              │ 10:01 WARN slow                               │
│              │                                               │
│              │                                               │
│              │                                               │
│              │                                               │
│              │                                               │
│              │                                               │
╰──────────────┴───────────────────────────────────────────────╯
 q  Quit   F5  Refresh                                          
```

`screen.render()` with no arguments uses the terminal's size. `fit_height=False` lets the body take its natural height; `margin` adds side columns.

`Live` redraws in place (it switches to the alternate screen, hides the cursor and writes only the lines that changed, since 3.3.0):

```python
import time
from flexablelib import Live

with Live(screen) as live:
    for tick in range(60):
        update_data(tick)
        live.update()               # or live.update(new_renderable)
        time.sleep(1)

Live(screen).run(step, interval=1.0, iterations=None)   # step(i) -> False stops
```

On a pipe or a file each frame is written once, plainly:

```python
import io
from flexablelib import Live

buffer = io.StringIO()
with Live(ProgressBar(40, label='job'), stream=buffer) as live:
    live.update()
print(repr(buffer.getvalue()))
```

```text
'job ████████████████████████████▍░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  40%\n'
```

`screen=False`, `hide_cursor=False`, `transient=True`, `force_terminal` and `stream` adjust that. `Live` alone does not read the keyboard; `App` ([TUI and Widgets](TUI-and-Widgets)) adds keys, focus and scrolling.

A complete dashboard: [`examples/dashboard.py`](https://github.com/Opus-Perpetuus/flexablelib/blob/main/examples/dashboard.py) (`python examples/dashboard.py --theme neon --live 10`).

## Limitations

- A border title cannot sit over a column junction: when no stretch of rule is long enough it is drawn above instead.
- Without `column_widths`, grid columns have equal width.
- Frame primitives (`flexablelib._frames`: `fit_line`, `slice_columns`, `border_grid`, `render_diff` ...) are internal and run in C with `flexablelib[speed]` — see [Performance and C Backend](Performance-and-C-Backend).
