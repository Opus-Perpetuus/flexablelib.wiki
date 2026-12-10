# Tables and Columns

`flexablelib.Table` is the heart of the library. This page walks through the options in the order you usually need them. Every attribute listed here is a property: set it before `print(table)` / `table.compose()`.

```python
from flexablelib import Table
```

## Building a table

```python
Table(rows=None, columns=None, headers=None, style_name='', missing_val='', header_style=None, responsive=False)
```

| You have | Use |
| --- | --- |
| a list of rows | `Table(rows=[...], headers=[...])` |
| a list of columns | `Table(columns=[...], headers=[...])` |
| records | `Table.from_dicts([...])`, `Table.from_records(rows, headers)` |
| files and other libraries | `from_csv`, `from_markdown`, `from_html`, `from_excel`, `from_pandas` — see [Import and Export](Import-and-Export) |
| data arriving over time | `table.add_row(...)`, `table.add_column(header, data)` or [`stream`](#streaming) |

```python
t = Table(columns=[['Ana', 'Luis'], [28, 31]], headers=['Name', 'Age'], style_name='rounded')
print(t)
t.add_row(['Marta', 45])
t.set_cell(0, 'Age', 29)          # column by header or by position
print(t.rows)                     # a copy of the data, with None in empty cells
print(t.shape, t.headers)
```

```text
╭──────┬─────╮
│ Name │ Age │
├──────┼─────┤
│ Ana  │  28 │
│ Luis │  31 │
╰──────┴─────╯
[['Ana', 29], ['Luis', 31], ['Marta', 45]]
(3, 2) ['Name', 'Age']
```

The table never parses strings that look like other types: `'007'` stays text. Set `parse_str_numbers = True` if you do want numeric-looking text treated as numbers (the readers turn it on for you; leading zeros are still left alone).

Rows may be ragged: short rows are padded with missing cells, and multi-line strings become multi-line cells.

```python
t = Table(rows=[['a', 'line one\nline two'], ['b']], headers=['k', 'v'], style_name='single')
print(t)
```

```text
┌───┬──────────┐
│ k │ v        │
├───┼──────────┤
│ a │ line one │
│   │ line two │
│ b │          │
└───┴──────────┘
```

## Index column

| Attribute | Meaning |
| --- | --- |
| `show_index` | add an index column (header `i`) |
| `index_title` | its header |
| `index_start`, `index_step` | first number and increment |
| `roman_index` | Roman numerals (`I`, `II`, ...) |

Row and column counts (`row_count`, `column_count`, `shape`) ignore the index column; the `internal_*` variants include it. A data column called `"i"` does not collide with the index.

```python
t = Table(rows=[['a'], ['b'], ['c']], headers=['Item'], style_name='rounded')
t.show_index = True
t.roman_index = True
t.index_title = '#'
print(t)
```

```text
╭────┬──────╮
│  # │ Item │
├────┼──────┤
│  0 │ a    │
│  I │ b    │
│ II │ c    │
╰────┴──────╯
```

## Headers

```python
t = Table(rows=[[1, 2], [3, 4]], headers=['x', 'y'], style_name='single')
t.show_headers = False
print(t)
t.show_headers = True
t.number_columns = True      # headers become 1, 2, ...
print(t)
```

```text
┌───┬───┐
│ 1 │ 2 │
│ 3 │ 4 │
└───┴───┘
┌───┬───┐
│ 1 │ 2 │
├───┼───┤
│ 1 │ 2 │
│ 3 │ 4 │
└───┴───┘
```

## Number and text formats

| Attribute | Effect |
| --- | --- |
| `float_format` | format spec for floats: `'.2f'`, `',.1f'`, `'.1%'`, `'{:,.2f}'` ... |
| `int_format` | the same for integers (`','`, `'05d'` ...) |
| `leading_zeros` | pad integers with zeros to N digits |
| `custom_format` | a callable `value -> str`, or `{column: callable}`, applied after the type formats |
| `strip_cells` | strip leading/trailing whitespace of text cells |
| `id_columns`, `id_names` | identifier columns that must not get thousands separators — see [Missing Values and Identifiers](Missing-Values-and-Identifiers) |

```python
t = Table(rows=[['a', 0.5, 7, '  padded  '], ['b', 0.25, 12, 'x']],
          headers=['k', 'ratio', 'n', 'text'], style_name='single')
t.float_format = '.1%'
t.leading_zeros = 3
t.strip_cells = True
t.custom_format = {'k': str.upper}
print(t)
```

```text
┌───┬───────┬─────┬────────┐
│ k │ ratio │   n │ text   │
├───┼───────┼─────┼────────┤
│ A │ 50.0% │ 007 │ padded │
│ B │ 25.0% │ 012 │ x      │
└───┴───────┴─────┴────────┘
```

Exponent notation aligns on the decimal axis with the rest of the float column. Shrinking a float column to fit a terminal drops decimals instead of chopping characters, so decimal alignment survives.

## Alignment

Default alignment follows the column's type: text left, numbers right (floats on the decimal point), booleans per `bool_align`.

| Attribute | Scope |
| --- | --- |
| `str_align`, `int_align`, `float_align`, `bool_align` | every column of that type (`'l'`, `'c'`, `'r'`) |
| `col_alignment` | `{header_or_index: 'l'|'c'|'r'}` — overrides the type default |
| `header_align` | the header cells |
| `valign`, `col_valign`, `cell_valign` | vertical alignment in multi-line rows (`'t'`, `'m'`, `'b'`) |
| `table_align`, `justify` | where the finished table sits in the available width |

```python
t = Table(rows=[['Ana', 28, 'x'], ['Luis', 5, 'y']], headers=['Name', 'Age', 'Flag'], style_name='single')
t.col_alignment = {'Name': 'r', 'Flag': 'c'}
t.header_align = 'c'
print(t)
```

```text
┌──────┬─────┬──────┐
│ Name │ Age │ Flag │
├──────┼─────┼──────┤
│  Ana │  28 │  x   │
│ Luis │   5 │  y   │
└──────┴─────┴──────┘
```

## Widths, padding and overflow

| Attribute | Meaning |
| --- | --- |
| `max_width` (alias `max_table_width`) | width the whole table must fit into; `None` uses the terminal |
| `fit_terminal(margin=0)` | set `max_width` from the terminal |
| `expand_to_window` | grow columns to fill the width |
| `column_max_width`, `column_min_width` | per column: an int, a sequence, or `{header: n}` |
| `cell_padding` | spaces on each side of every cell |
| `show_margin` | keep or drop the blank column each style puts at the sides |
| `overflow` | what happens to cells wider than their column: `'wrap'`, or `'truncate'` / `'ellipsis'` (cut with `...`) |
| `auto_wrap` | older switch: `True` wraps cells when needed, `False` trims them |
| `too_narrow_message` | text shown when nothing legible fits |

```python
t = Table(rows=[['Guadalajara', 'A long free-text comment that goes on'],
                ['CDMX', 'short']], headers=['City', 'Comment'], style_name='rounded')
t.max_width = 36
t.overflow = 'wrap'
print(t)
t.overflow = 'ellipsis'
print(t)
t.column_min_width = {'City': 12}
t.cell_padding = 2
t.max_width = None
print(t)
```

```text
╭─────────────┬───────────────────╮
│ City        │ Comment           │
├─────────────┼───────────────────┤
│ Guadalajara │ A long free-text  │
│             │ comment that goes │
│             │ on                │
│ CDMX        │ short             │
╰─────────────┴───────────────────╯
╭─────────────┬───────────────────╮
│ City        │ Comment           │
├─────────────┼───────────────────┤
│ Guadalajara │ A long free-te... │
│ CDMX        │ short             │
╰─────────────┴───────────────────╯
╭────────────────┬─────────────────────────────────────────╮
│  City          │  Comment                                │
├────────────────┼─────────────────────────────────────────┤
│  Guadalajara   │  A long free-text comment that goes on  │
│  CDMX          │  short                                  │
╰────────────────┴─────────────────────────────────────────╯
```

`natural_width()` returns the width the table takes when nothing squeezes it.

## Borders: rules and styles

`style_name` chooses one of the [54 styles](Styles-and-Themes). On top of that:

| Attribute | Meaning |
| --- | --- |
| `hrules` | `None`/`'all'` (style default), `'frame'` (top and bottom only), `'header'` (no body separators) or `'none'` |
| `vrules` | `None`/`'all'` (style default), `'frame'` (outer edges only) or `'none'` |
| `add_divider(after_row)`, `add_dividers(*rows)`, `divide_every(n, start=0)`, `clear_dividers()` | horizontal rules after chosen body rows |
| `border_text(text, where='top', color=None, offset=None, align='left')` | write text on a border line; `clear_border_texts()` removes them |
| `panel`, `shadow` | an outer box (`True` or a style name) and a drop shadow |

```python
t = Table(rows=[['a', 1], ['b', 2], ['c', 3], ['Total', 6]], headers=['k', 'v'], style_name='single')
t.add_divider(after_row=2)
t.border_text(' Report ', 'top', align='center')
print(t)
t.hrules = 'frame'
print(t)
t.hrules = None
t.panel = 'double'
t.shadow = True
print(t)
```

```text
┌─ Report ──┐
│ k     │ v │
├───────┼───┤
│ a     │ 1 │
│ b     │ 2 │
│ c     │ 3 │
├───────┼───┤
│ Total │ 6 │
└───────┴───┘
┌─ Report ──┐
│ k     │ v │
│ a     │ 1 │
│ b     │ 2 │
│ c     │ 3 │
├───────┼───┤
│ Total │ 6 │
└───────┴───┘
╔═════════════╗ 
║┌─ Report ──┐║░
║│ k     │ v │║░
║├───────┼───┤║░
║│ a     │ 1 │║░
║│ b     │ 2 │║░
║│ c     │ 3 │║░
║├───────┼───┤║░
║│ Total │ 6 │║░
║└───────┴───┘║░
╚═════════════╝░
 ░░░░░░░░░░░░░░░
```

## Titles and captions

| Attribute | Meaning |
| --- | --- |
| `title`, `subtitle` | lines above the table |
| `caption` | a line below |
| `title_position` | `'above'` or `'border'` (inside the top rule) |
| `caption_position` | `'below'` or `'border'` |
| `title_align` | `'l'`, `'c'`, `'r'` for title, subtitle and caption |
| `title_color` | colour spec |

```python
t = Table(rows=[['Ana', 28, 'Guadalajara'], ['Luis', 31, 'Monterrey']],
          headers=['Name', 'Age', 'City'], style_name='rounded')
t.title = 'People'
t.subtitle = 'Q4'
t.caption = '2 rows'
print(t)
t.title_position = 'border'
t.caption_position = 'border'
t.title_align = 'l'
print(t)
```

```text
           People
             Q4
╭──────┬─────┬─────────────╮
│ Name │ Age │ City        │
├──────┼─────┼─────────────┤
│ Ana  │  28 │ Guadalajara │
│ Luis │  31 │ Monterrey   │
╰──────┴─────┴─────────────╯
           2 rows
Q4
╭──────┬─────┬─ People ────╮
│ Name │ Age │ City        │
├──────┼─────┼─────────────┤
│ Ana  │  28 │ Guadalajara │
│ Luis │  31 │ Monterrey   │
╰──────┴─────┴─ 2 rows ────╯
```

A border title only replaces plain rule glyphs: it never covers a corner or a column junction. When no stretch of rule is long enough it is drawn above instead.

## Merging cells

Render a rectangular block as one cell. Coordinates are inclusive, zero-based and ignore the index column.

```python
t = Table(rows=[['Q1', 10, 20], ['Q2', 30, 40], ['Total', 0, 0]],
          headers=['Quarter', 'North', 'South'], style_name='single')
t.merge_cells(2, 1, 2, 2, value='100', align='c')   # across columns
print(t)
t.unmerge_all()
t.merge_cells(0, 0, 1, 0, value='H1')                # down rows
print(t)
```

```text
┌─────────┬───────┬───────┐
│ Quarter │ North │ South │
├─────────┼───────┼───────┤
│ Q1      │    10 │    20 │
│ Q2      │    30 │    40 │
│         ├───────┴───────┤
│ Total   │      100      │
└─────────┴───────────────┘
┌─────────┬───────┬───────┐
│ Quarter │ North │ South │
├─────────┼───────┼───────┤
│         │    10 │    20 │
│   H1    │    30 │    40 │
│ Total   │     0 │     0 │
└─────────┴───────┴───────┘
```

A merge never widens the table: columns are sized by their unmerged content, so text longer than its span is truncated. `merged_regions` lists what is merged.

## Sorting, filtering, hiding

Every export and view honours the same settings:

| Attribute | Meaning |
| --- | --- |
| `sort_by` | a header, a 0-based position, or `key(row)` callable |
| `sort_reverse` | descending |
| `row_filter` | `callable(row) -> bool`; false rows are not shown |
| `hide_columns` | headers or positions to leave out |
| `show_empty_rows`, `show_empty_columns`, `suppress_empty` | hide empty rows/columns |
| `footer_rows`, `footer_color` | treat the last N rows as a footer band |

`table.rows` is not affected by any of them; it is the data as stored.

```python
t = Table(rows=[['Ana', 28, 'x'], ['Luis', 31, 'y'], ['Marta', 45, 'z']],
          headers=['Name', 'Age', 'Tag'], style_name='rounded')
t.sort_by = 'Age'
t.sort_reverse = True
t.row_filter = lambda row: row[1] > 28
t.hide_columns = ['Tag']
print(t)
print(t.to_records())          # exports follow the same view
```

```text
╭───────┬─────╮
│ Name  │ Age │
├───────┼─────┤
│ Marta │  45 │
│ Luis  │  31 │
╰───────┴─────╯
[{'Name': 'Marta', 'Age': 45}, {'Name': 'Luis', 'Age': 31}]
```

## Pagination

```python
t = Table(rows=[[i, i * i] for i in range(1, 6)], headers=['n', 'n^2'], style_name='single')
for page in t.paginate(page_length=2, page_label=True):
    print(page)
```

```text
 page 1/3
┌───┬─────┐
│ n │ n^2 │
├───┼─────┤
│ 1 │   1 │
│ 2 │   4 │
└───┴─────┘
 page 2/3
┌───┬─────┐
│ n │ n^2 │
├───┼─────┤
│ 3 │   9 │
│ 4 │  16 │
└───┴─────┘
 page 3/3
┌───┬─────┐
│ n │ n^2 │
├───┼─────┤
│ 5 │  25 │
└───┴─────┘
```

`freeze_header=True` repeats the header on each page.

## Streaming

`stream(rows, append=False)` yields table lines as rows arrive, without waiting for all of them:

```python
t = Table(headers=['n', 'sq'], style_name='single')
for line in t.stream(([i, i * i] for i in range(3))):
    print(line)
```

```text
┌───┬────┐
│ n │ sq │
├───┼────┤
│ 0 │  0 │
│ 1 │  1 │
│ 2 │  4 │
└───┴────┘
```

## Transposing

```python
t = Table(rows=[['Ana', 28], ['Luis', 31]], headers=['Name', 'Age'], style_name='single')
print(t.transpose())
```

```text
┌───────┬──────┬──────┐
│ field │ row0 │ row1 │
├───────┼──────┼──────┤
│ Name  │ Ana  │ Luis │
│ Age   │ 28   │ 31   │
└───────┴──────┴──────┘
```

`rotate()` is an alias.

## Responsive tables and cards

`table.render(width)` picks the best of: the table as it is, without low-priority columns, squeezed, or one card per row. Details in [Layout and Grid](Layout-and-Grid#responsive-tables).

## Colours

Whole-table, column, row, cell and rule-based colours are documented in [Colors](Colors).

## Notes

- Nested tables work: a `Table` can be a cell value. To put a `Card` or `Grid` in a table, use it as the *body* of a `Card` instead, or place both side by side in a `Grid`.
- Everything that prints a table goes through `compose()`; `str(table)` is the same string.
- `possible_styles` lists the valid style names.
