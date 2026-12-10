# API Reference

Generated from flexablelib **3.7.18** (`flexablelib`, `flexablelib-tui`, `flexablelib-components`). Descriptions are the first sentence of each docstring; the guide pages explain behaviour and show examples. Full docstrings: `help(flexablelib.Table)` or `help(flexablelib.Table.paginate)`.

## Contents

- [Public names](#public-names)
- [Table](#table)
- [Card](#card)
- [Grid](#grid)
- [GridCell](#gridcell)
- [Module functions](#module-functions)
- [flexablelib-tui](#flexablelib-tui)
- [flexablelib-components](#flexablelib-components)

## Public names

`from flexablelib import ...`:

`Table`, `TableComposition`, `SeparatorLine`, `Card`, `Grid`, `GridCell`, `ProgressBar`, `Sparkline`, `BarChart`, `StatusBar`, `KeyHints`, `LogView`, `Text`, `Rule`, `Screen`, `Live`, `is_id_column`, `ID_COLUMN_NAMES`

Table attribute defaults, in short: `style_name=''` (a plain ASCII style), `show_index=False`, `show_headers=True`, `missing_value=''`, `use_colors=None` (automatic), `overflow=None`, `max_width=None` (terminal width).

## Table

```python
Table(rows=None, columns=None, headers=None, style_name='', missing_val='', header_style=None, responsive=False)
```

**Methods**

| Method | Description |
| --- | --- |
| `add_column(header=None, data: Union[list, tuple] = None) -> None` | Add a column to the table. Can be left empty to add an empty column. |
| `add_divider(after_row=None)` | Draw a horizontal rule after a data row. |
| `add_dividers(*indexes)` | Place several horizontal rules at once. |
| `add_row(data: Union[list, tuple] = None) -> None` | Add a row to the table. Can be left empty to add an empty row. |
| `apply_theme(name)` | Apply a named theme: style plus header/border/zebra colours. |
| `border_text(text, where='top', color=None, offset=None, align='left')` | Overlay `text` on a border line (inspired by tabled `LineText`). |
| `clear_border_texts()` | Remove every overlay registered with `border_text`. |
| `clear_dividers()` | Remove every divider placed with `add_divider`. |
| `compose() -> str` | Crafts the table and returns it as a string. |
| `divide_every(n, start=0)` | Insert a divider after every `n` body rows, starting at `start`. |
| `fit_terminal(margin=0)` | Set `max_width` to the current terminal width minus `margin`. |
| `from_csv(source, parse_numbers=True, has_header=True, delimiter=',', encoding='utf-8', dialect=None, quoting=None, quotechar=None, escapechar=None, doublequote=None, lineterminator=None, skipinitialspace=None, strict=None, **options)` | Build a table from a CSV path or open handle. |
| `from_dicts(records, parse_numbers=False, **options)` | Build a table from a sequence of mappings, one per row. |
| `from_excel(path, sheet=None, has_header=True, parse_numbers=False, **options)` | Build a table from a worksheet in an .xlsx file. |
| `from_html(source, index=0, parse_numbers=True, encoding='utf-8', **options)` | Build a table from an HTML table element. |
| `from_markdown(source, parse_numbers=True, **options)` | Build a table from a GitHub-flavoured Markdown pipe table string. |
| `from_pandas(dataframe, include_index=False, **options)` | Build a table from a pandas DataFrame or Series. |
| `from_records(rows, headers=None, parse_numbers=True, **options)` | Build a table from a sequence of rows. |
| `is_id_column(header, column_i=None)` | Whether `header` (or position `column_i`) is an id column. |
| `merge_cells(first_row, first_column, last_row=None, last_column=None, value=None, align='c', color=None)` | Render a rectangular block of cells as a single cell. |
| `natural_width()` | Width the table takes when nothing squeezes it. |
| `paginate(page_length=20, freeze_header=True, page_label=False)` | Split the table into composed string pages of `page_length` body rows. |
| `render(width=None)` | Draw the table for `width` columns (default: `max_width`, else the terminal width), responsively: |
| `render_mode(width=None)` | What `render` would draw at `width`: `'table'`, `'hidden'` (low-priority columns hidden, squeezed too if that is still needed), `'compact'` (squeezed … |
| `rotate(**options)` | Alias of `transpose` (tabled naming). |
| `set_cell(row: int, column: Union[int, str], value) -> None` | Replace the value of one cell. |
| `stream(rows, append=False)` | Yield table lines as rows arrive (beautifultable-style streaming). |
| `to_asciidoc(include_index=False)` | Render as an AsciiDoc table (`\|===` style). |
| `to_cards(title_field=None, subtitle_field=None, fields=None, footer_field=None, **options)` | One `Card` per displayed row. |
| `to_csv(target=None, include_index=False, delimiter=',', encoding='utf-8', dialect=None, quoting=None, quotechar=None, escapechar=None, doublequote=None, lineterminator=None, skipinitialspace=None, strict=None)` | Write the table as CSV. |
| `to_excel(path, sheet_name='Sheet1', include_index=False, autofit=True, freeze_header=True)` | Write an .xlsx workbook. |
| `to_html(target=None, title='Table', paginate=25, include_index=False, searchable=True, encoding='utf-8')` | Write a self-contained HTML page with sorting, filtering and paging. |
| `to_latex(include_index=False)` | Render as a LaTeX `tabular` environment. |
| `to_markdown(include_index=False, align=True)` | Render as a GitHub-flavoured Markdown table. |
| `to_records(include_index=False, formatted=False)` | The table as a list of dicts, one per row, in display order. |
| `to_rst(include_index=False)` | Render as a reStructuredText grid table. |
| `transpose(**options)` | Return a new table with rows and columns swapped (display rotate). |
| `unmerge_all()` | Remove every merge. |

**Attributes**

| Attribute | Access | Description |
| --- | --- | --- |
| `auto_wrap` | read/write | `True` wraps cells that do not fit, `False` (default) trims them. |
| `bool_align` | read/write | Alignment for every boolean column. See `str_align`. |
| `border_color` | read/write | Colour applied to every border character. |
| `breakpoints` | read/write | Responsive thresholds. `{'cards': 60}` (or just `60`) shows cards whenever the width is below 60 columns; `{'min_column': 8}` is the narrowest a column may be … |
| `caption` | read/write | Optional text drawn below the table, centred on the table width. |
| `caption_position` | read/write | `'below'` (default) or `'border'` (set into the bottom rule). |
| `card_options` | read/write | Keyword arguments for the `Card` objects `to_cards` and responsive rendering build (`title_field`, `subtitle_field`, `fields`, … |
| `cell_colors` | read/write | Per-cell colour map. |
| `cell_padding` | read/write | Spaces on each side of every cell, overriding the style margin. |
| `cell_valign` | read/write | Per-cell vertical alignment map `{(row, col): 't'\|'m'\|'b'}`. `col` may be a header name or 0-based index. |
| `col_alignment` | read/write | Alignment for particular columns, overriding the type default. |
| `col_valign` | read/write | Per-column vertical alignment: a code, list/tuple of codes, or `{header_or_index: code}`. |
| `color_rule` | read/write | A callable deciding the colour of individual cells. |
| `column_colors` | read/write | Colour per column, keyed by header name. |
| `column_count` | read-only | Returns the count of columns conditioned byt the `show_empty_columns` property. |
| `column_max_width` | read/write | Largest each column may measure, as an int, sequence, or header map. |
| `column_min_width` | read/write | Smallest each column may measure, as an int, sequence, or header map. |
| `column_priority` | read/write | `{header_or_index: priority}` for responsive rendering. Columns default to priority 1 and are never hidden; when the table does not fit, the highest priority number … |
| `columns` | read-only | The data of the table by columns. |
| `custom_format` | read/write | Per-column or global formatter applied after type-specific ones. |
| `empty_columns_i` | read-only | A list with the indexes of the empty columns. |
| `empty_rows_i` | read-only | A list with the indexes of the empty rows. |
| `expand_to_window` | read/write | When true, grow columns so the table fills the available width. |
| `float_align` | read/write | Alignment for every float column. See `str_align`. |
| `float_format` | read/write | How float cells are printed. |
| `footer_color` | read/write | Colour spec applied to the trailing `footer_rows` band. |
| `footer_rows` | read/write | Number of trailing body rows treated as a footer band. |
| `header_align` | read/write | Alignment for header cells only. |
| `header_color` | read/write | Colour applied to the header row. |
| `headers` | read-only | The titles or headers of each column. A generic name appears if no name was provided for the column. |
| `hide_columns` | read/write | Column names or indexes to omit from display (go-pretty suppress). |
| `hrules` | read/write | Horizontal rule mode: `None`/`'all'` (style default), `'frame'` (top/bottom only), `'header'` (no body separators), or `'none'`. |
| `id_columns` | read/write | Integer columns that hold identifiers (folios, IDs, codes, years): `int_format` -- thousands separators included -- does not apply to them, so folio `1281` … |
| `id_names` | read/write | The words that make a column an id column when `id_columns` is `'auto'`: `None` uses :data:`flexablelib.ID_COLUMN_NAMES`; a list replaces it (`['folio', … |
| `index_start` | read/write | The starting number of the index count. |
| `index_step` | read/write | Amount between each index number. |
| `index_title` | read/write | Header label for the index column when `show_index` is True. |
| `int_align` | read/write | Alignment for every integer column. See `str_align`. |
| `int_format` | read/write | How integer cells are printed. Same forms as `float_format`. Columns named in `id_columns` are left out. |
| `internal_column_count` | read-only | Returns the count of rows including the index column and the empty rows (even if hidden). |
| `internal_columns` | read-only | Includes columns that the class adds internally, for now only the index column (when shown). |
| `internal_headers` | read-only | Headers that includes the index column (when shown). |
| `internal_row_count` | read-only | Returns the count of rows including the index column and the empty rows (even if hidden). |
| `internal_rows` | read-only | The data of the table as rows, including the index column (when shown). |
| `justify` | read/write | Alias of `table_align` (whole-table left/center/right). |
| `leading_zeros` | read/write | Pad integer cells with leading zeros to this many digits. |
| `max_table_width` | read/write | Alias of `max_width` (PrettyTable / comfy-table naming). |
| `max_width` | read/write | Width the table must fit into, or None to use the terminal width. |
| `merged_regions` | read-only | The merges in place, as a list of `MergedRegion`. |
| `missing` | read-only | The sentinel value that marks a cell as absent. |
| `missing_val` | read/write | Alias of `missing_value`. |
| `missing_value` | read/write | A placeholder for missing cells, including explicit None (since 2.3). |
| `number_columns` | read/write | When True, data column headers display as `1`, `2`, … (1-based). |
| `overflow` | read/write | How cells behave when wider than their column: `'wrap'`, `'truncate'`, or `None` to defer to `auto_wrap`. |
| `panel` | read/write | When true (or a box style name), wrap the composed table in an outer frame. Inspired by tabled Panel / Spectre Panel. |
| `parse_str_numbers` | read/write | Whether text that looks numeric is treated as a number. |
| `possible_styles` | read-only | Returns a tuple with the admitted style names. |
| `responsive` | read/write | When true, `str(table)` / `print(table)` go through `render`: the table adapts to the terminal width, compacting and finally switching to cards when it … |
| `roman_index` | read/write | When True with `show_index`, index values render as Roman numerals. |
| `row_colors` | read/write | Colour per row, keyed by row index. |
| `row_count` | read-only | Returns the count of rows conditioned byt the `show_empty_rows` property. |
| `row_filter` | read/write | Callable `(row) -> bool`; rows that return false are not rendered. |
| `row_stripe` | read/write | Alias of `zebra`. |
| `rows` | read-only | A copy of the table's data as rows. |
| `shadow` | read/write | When true (or a character), draw a drop-shadow on the right and bottom of the composed table (or of the panel, when both are set). |
| `shape` | read-only | `(rows, columns)` as currently counted for display. |
| `show_empty_columns` | read/write | `True` (default) shows empty columns, `False` hides them. |
| `show_empty_rows` | read/write | `True` (default) shows empty rows, `False` hides them. |
| `show_headers` | read/write | `True` (default) shows the header row, `False` hides it. |
| `show_index` | read/write | `True` adds an index column on the left; default `False`. |
| `show_margin` | read/write | Whether cells keep the blank column the style puts on each side. |
| `sort_by` | read/write | Column header, 0-based index, or callable `key(row)` used to order rows at render time. |
| `sort_reverse` | read/write | When true, `sort_by` orders descending. |
| `str_align` | read/write | Alignment for every string column: `'l'`, `'c'` or `'r'`. |
| `strip_cells` | read/write | When True, strip leading/trailing whitespace from string cells on display (storage untouched). |
| `style_composition` | read-only | A named tuple that indicates the characters used for each line of the table. |
| `style_name` | read/write | The name of the style used to print the table. |
| `subtitle` | read/write | Optional second line under the title, drawn above the table (dim when colours are on). Stays above the frame even when the title is set into the border. |
| `suppress_empty` | read/write | When True, hide both empty rows and empty columns (`show_empty_rows` / `show_empty_columns` become False). |
| `table_align` | read/write | Where the finished table sits in the available width. |
| `title` | read/write | Optional text drawn above the table, centred on the table width. |
| `title_align` | read/write | Alignment of title, subtitle and caption: `'l'`, `'c'`, `'r'`. |
| `title_color` | read/write | Colour spec for the title (`None`: plain). |
| `title_position` | read/write | Where the title goes: `'above'` (default, a line over the table) or `'border'` (set into the top rule: `╭─ Title ───╮`). A border title never covers a corner or … |
| `too_narrow_message` | read/write | Text shown instead of the table when it cannot fit legibly. |
| `use_colors` | read/write | Whether to emit colour: True, False, or None to decide automatically. |
| `valign` | read/write | Default vertical cell alignment inside a multi-line row: `'t'`, `'m'`, or `'b'` (texttable-style). Overridden by `col_valign` and `cell_valign`. |
| `vrules` | read/write | Vertical rule mode: `None`/`'all'` (style default), `'frame'` (outer edges only), or `'none'`. |
| `zebra` | read/write | Alternating body-row colours (Rich `row_styles` / zebra striping). |

## Card

```python
Card(title=None, subtitle=None, fields=None, footer=None, body=None, actions=None, style_name='rounded', theme=None, title_align='l', title_position='auto', align='l', label_align='l', field_columns=1, field_layout='auto', field_gap=2, field_rules=None, width=None, max_width=None, min_width=None, padding=None, height=None, use_colors=None, title_color='bold', subtitle_color='dim', label_color='dim', value_color=None, value_colors=None, footer_color='dim', border_color=None, color=None, zebra=None, panel=False, shadow=False, panel_color=None, shadow_color=None)
```

**Methods**

| Method | Description |
| --- | --- |
| `add_field(label, value)` | Append one `label: value` pair; returns `self`. |
| `apply_theme(name)` | Take a table theme's style and colours. |
| `natural_width()` | Width the card takes when nothing constrains it. |
| `render(width=None, height=None)` | Draw the card. |

**Attributes**

| Attribute | Access | Description |
| --- | --- | --- |
| `field_columns` | read/write |  |
| `fields` | read/write | The `(label, value)` pairs, in order. |
| `style_name` | read/write |  |
| `title_position` | read/write |  |

## Grid

```python
Grid(children=None, columns='auto', gap=2, row_gap=1, min_width=None, max_width=None, width=None, equal_height=True, align='l', column_widths=None, row_heights=None, height=None, border=None, border_color=None, title_color='bold', padding=None, collapse_below=None, valign='top', use_colors=None, fill_gaps=True)
```

**Methods**

| Method | Description |
| --- | --- |
| `add(child, span=1, **options)` | Append a child; returns `self`. |
| `column_count(width=None)` | How many columns the grid uses at `width`. |
| `natural_width()` |  |
| `render(width=None, height=None)` | Draw the grid into `width` columns (default: terminal width). |
| `visible_children(width=None)` | The children shown at `width` (`hide_below` applied). |

**Attributes**

| Attribute | Access | Description |
| --- | --- | --- |
| `border` | read/write |  |
| `column_widths` | read/write |  |
| `columns` | read/write |  |
| `row_heights` | read/write |  |

## GridCell

```python
GridCell(child, span=1, align='l', row_span=1, valign=None, title=None, title_align='l', color=None, stretch=None, padding=None, hide_below=None, row=None, column=None)
```

## Module functions

### `flexablelib.colors`

| Function | Description |
| --- | --- |
| `parse_spec(spec: Union[str, int, NoneType]) -> str` | Turn a colour specification into the escape sequence that starts it. |
| `colorize(text: str, spec: Union[str, int, NoneType]) -> str` | Wrap text in the given colour, closing it with a reset. |
| `supports_color(stream=None) -> bool` | Whether colour should be emitted to the given stream. |
| `color_depth() -> str` | `'16'`, `'256'` or `'truecolor'`: how many colours a spec may use. |
| `strip_if_unsupported(text: str, stream=None) -> str` | Remove colour from text when the destination cannot display it. |
| `spec_to_css(spec: Union[str, int, NoneType]) -> str` | Inline CSS `color` / `background-color` from a colour spec. |
| `foreground_hex(spec: Union[str, int, NoneType]) -> Optional[str]` | sRGB hex (no `#`) for the text colour a spec paints, if any. |
| `background_hex(spec: Union[str, int, NoneType]) -> Optional[str]` | sRGB hex (no `#`) for the background a spec paints, if any. |

`COLOURS`, `ATTRIBUTES` and `ColourError` are exported too.

### `flexablelib.text_width` and `flexablelib.fast`

| Function | Description |
| --- | --- |
| `visible_width(text: str) -> int` | Terminal columns occupied by a string. |
| `char_width(char: str) -> int` | Terminal columns occupied by a single character: 0, 1, or 2. |
| `strip_ansi(text: str) -> str` | Remove every escape sequence, leaving only the characters that print. |
| `has_ansi(text: str) -> bool` | True if the string carries any escape sequence. |
| `pad_to_width(text: str, width: int, align: str = 'l', fill: str = ' ') -> str` | Pad to an exact visible width. |
| `truncate_to_width(text: str, width: int, suffix: str = '...') -> str` | Cut to at most `width` visible columns, marking the cut with `suffix`. |
| `wrap_to_width(text: str, width: int) -> List[str]` | Break into lines of at most `width` visible columns, preferring word breaks. |
| `slice_by_width(text: str, start: int, end: int) -> str` | The part of `text` occupying visible columns `[start, end)`. |
| `partition_by_width(text: str, start: int, end: int) -> Tuple[str, str, str]` | Split a string at two visible-column offsets. |
| `splice_by_width(text: str, start: int, end: int, replacement: str) -> str` | Replace the visible columns `[start, end)` of `text` with `replacement`. |
| `strip_by_width(text: str) -> str` | Drop leading and trailing whitespace, keeping every escape sequence. |
| `expand_tabs(text: str, tabsize: int = 8) -> str` | Replace every tab with the spaces that reach the next tab stop. |
| `tokenize(text: str) -> Iterator[Tuple[str, str]]` | Split into ('ansi', sequence) and ('text', run) pairs, in order. |
| `measured_clusters(text: str) -> Iterator[Tuple[str, int]]` | Walk an escape-free string as (cluster, width) pairs. |
| `sgr_is_open(text: str) -> bool` | Whether `text` leaves a colour or attribute switched on at its end. |

`flexablelib.fast` exposes the same functions backed by the C extension when available, plus `implementation()` and `widths_of`.

### Identifier helpers

| Name | Description |
| --- | --- |
| `is_id_column(name, names=None, quantity_words=None)` | whether a column name says "identifier" ([Missing Values and Identifiers](Missing-Values-and-Identifiers)) |
| `ID_COLUMN_NAMES` | the words `id_columns='auto'` looks for |

## Widgets (in `flexablelib`, implemented in `flexablelib-tui`)

| Widget | Signature |
| --- | --- |
| `ProgressBar` | `(value, total=100, label=None, width=None, show_percent=True, value_format=None, color='green', empty_color='bright_black', label_color=None, thresholds=None, fill_char='█', empty_char='░', label_width=None, value_width=None, use_colors=None)` |
| `Sparkline` | `(values, width=None, color=None, low=None, high=None, label=None, show_last=False, value_format='{0:g}', chars='▁▂▃▄▅▆▇█', label_color=None, label_width=None, use_colors=None)` |
| `BarChart` | `(data, width=None, color='cyan', colors=None, show_values=True, value_format='{0:,.0f}', sort=False, max=None, label_color=None, fill_char='█', use_colors=None)` |
| `StatusBar` | `(left='', center='', right='', color='black on cyan', width=None, padding=1, use_colors=None)` |
| `KeyHints` | `(keys, key_color='black on white', label_color=None, separator='  ', width=None, align='l', use_colors=None)` |
| `LogView` | `(lines=None, height=None, width=None, wrap=False, tail=True, level_colors=None, color_lines=False, max_lines=1000, use_colors=None)` |
| `Text` | `(text, align='l', color=None, wrap=True, width=None, use_colors=None)` |
| `Rule` | `(title=None, char='─', align='c', color='bright_black', title_color='bold', width=None, use_colors=None)` |
| `Screen` | `(body=None, header=None, footer=None, width=None, height=None, fit_height=True, margin=0)` |
| `Live` | `(renderable=None, stream=None, screen=True, hide_cursor=True, transient=False, force_terminal=None, width=None, height=None, diff=True)` |

## flexablelib-tui

`import flexablelib_tui`. Names: `ProgressBar`, `Sparkline`, `BarChart`, `StatusBar`, `KeyHints`, `LogView`, `Text`, `Rule`, `Screen`, `Live`, `render_height`, `Key`, `MouseEvent`, `KeyParser`, `WindowsKeyParser`, `parse_keys`, `normalize_key`, `key_label`, `KeyMap`, `Capabilities`, `detect_capabilities`, `Terminal`, `App`, `Component`, `ScrollView`, `overlay`, `graphics`, `GraphicsInfo`, `detect_graphics`.

## App

```python
App(body=None, header=None, footer=None, bindings=None, interval=None, on_tick=None, mouse=False, stream=None, terminal=None, use_colors=None, keymap=None, screen_reader=None, announce=None, reduced_motion=None, ascii=None, focus_marker=None, min_size=None, title=None, lang=None, theme=None)
```

**Methods**

| Method | Description |
| --- | --- |
| `announce(text, priority='polite')` | Tell screen-reader users `text` (see `announce=`). |
| `components()` |  |
| `dispatch(key)` | Route one key; returns True when something used it. |
| `exit(result=None)` | Stop the loop; `run()` returns `result`. |
| `focus(component)` |  |
| `focus_next()` |  |
| `focus_previous()` |  |
| `focusables(tab=False)` | Components that can take focus now, in focus order: positive `tab_index` first (ascending), then screen order. With `tab`, the ones `tab_index=-1` leaves out of … |
| `hit(x, y)` | The components under cell `(x, y)`, innermost first (empty when a dialog covers the cell or a modal dialog blocks it). |
| `key_hints()` | `[(key label, description)]` of the documented bindings, for a `KeyHints` footer or a help screen. |
| `linear_text()` | The screen as screen readers want it: one line per meaningful component, `role` and label first, the focused one marked `>`, dialogs and notifications included. |
| `notify(message, kind='info', seconds=3.0)` | A short message in the top-right corner for `seconds`; screen readers hear it with its kind (`'Éxito: Guardado'`). |
| `origin(component)` | `(x, y)` of the component's top-left cell in the last frame. |
| `pop(layer=None)` | Close the top dialog (or `layer`) and give the focus back. |
| `push(layer, position='center', modal=True)` | Show `layer` over the screen. `position` is `'center'`, `'top'`, `'bottom'`, `'top-right'`, `'bottom-right'` or an `(x, y)` cell (negative counts from … |
| `quit(result=None)` | Stop the loop; `run()` returns `result`. |
| `read_screen()` | Announce the whole screen as linear text (Ctrl+R). |
| `refresh()` | Mark the screen for redrawing. |
| `render(width=None, height=None)` |  |
| `run(keys=None, size=None, max_frames=None)` | Run until `exit()`. With `keys` (an iterable of key names or `Key`), run headless: no terminal, the keys fed one by one, the frame redrawn after each; … |
| `settings()` | The accessibility settings in force while this app works. |
| `show_help()` | A dialog listing the shortcuts (F1); any key closes it. |
| `walk(root=None)` | Every node under `root` (default: the screen and dialogs). |

**Attributes**

| Attribute | Access | Description |
| --- | --- | --- |
| `screen_reader` | read-only |  |

### Other tui names

| Name | Signature |
| --- | --- |
| `ScrollView` | `(content='', height=None, follow=False, scrollbar=True, color='bright_black', focus_color='cyan', step=3, follow_focus=True, **kwargs)` |
| `KeyMap` | `(remap=None, actions=None, defaults=True)` |
| `Terminal` | `(stdin=None, stdout=None, mouse=False, paste=True, focus=False, keyboard='auto', releases=False, windows='auto')` |
| `Component` | `(bindings=None, use_colors=None, disabled=False, a11y_label=None, description=None, role=None, tab_index=None)` |

`flexablelib_tui.accessibility` holds `settings`, `configure`, `audit`, `describe`, `status_symbol`, `contrast_ratio`, `simulate_cvd`, `delta_e` ([Accessibility](Accessibility)).

## flexablelib-components

`import flexablelib_components as C`. The catalogue with descriptions is on the [Components](Components) page. Every constructor signature:

| Component | Signature |
| --- | --- |
| `Theme` | `(accent='cyan', muted='bright_black', text=None, selection='bold black on cyan', border='bright_black', info='#5f87ff', success='green', warning='yellow', error='bright_red', title='bold', field='on #262626', background='#000000', foregr…` |
| `Input` | `(label=None, value=None, name=None, help=None, required=False, validators=None, on_change=None, on_submit=None, width=None, **kwargs)` |
| `Box` | `(child, title=None, style='rounded', padding=1, height=None, footer=None, **kwargs)` |
| `Button` | `(label, on_press=None, kind='default', shortcut=None, **kwargs)` |
| `TextInput` | `(label=None, value='', placeholder='', max_length=None, allowed=None, transform=None, mask_char=None, **kwargs)` |
| `PasswordInput` | `(label=None, value='', mask_char='•', **kwargs)` |
| `NumberInput` | `(label=None, value=None, minimum=None, maximum=None, step=1, decimals=None, **kwargs)` |
| `ExpressionInput` | `(label=None, value=None, **kwargs)` |
| `MoneyInput` | `(label=None, value=None, symbol='$', decimals=2, **kwargs)` |
| `MaskedInput` | `(label=None, value='', mask='phone', raw=False, transform='upper', **kwargs)` |
| `TextArea` | `(label=None, value='', rows=5, placeholder='', submit_key='ctrl+s', wrap=True, **kwargs)` |
| `JsonInput` | `(label=None, value=None, indent=2, **kwargs)` |
| `ScanInput` | `(label=None, on_scan=None, pattern=None, min_length=None, max_length=None, strip_prefix='', strip_suffix='', unique=False, duplicate_ms=800, history_size=50, clock=<built-in function monotonic>, keep_value=True, **kwargs)` |
| `Checkbox` | `(label=None, value=False, **kwargs)` |
| `Switch` | `(label=None, value=False, labels=('No', 'Sí'), **kwargs)` |
| `RadioGroup` | `(label=None, options=(), value=None, layout='vertical', **kwargs)` |
| `CheckboxGroup` | `(label=None, options=(), value=None, layout='vertical', **kwargs)` |
| `Select` | `(label=None, options=(), value=None, max_visible=6, placeholder='Selecciona…', **kwargs)` |
| `Autocomplete` | `(label=None, options=(), value='', max_suggestions=5, strict=False, **kwargs)` |
| `ColorInput` | `(label=None, value='', palette=None, **kwargs)` |
| `IconPicker` | `(label=None, value=None, icons=None, columns=8, rows=3, **kwargs)` |
| `CoordinatesInput` | `(label=None, value=None, decimals=6, **kwargs)` |
| `FileInput` | `(label=None, value=None, directory=None, extensions=None, multiple=False, show_hidden=False, max_visible=8, **kwargs)` |
| `SignatureInput` | `(label=None, value=None, columns=40, rows=8, ink='█', **kwargs)` |
| `Calendar` | `(value=None, on_select=None, locale='es', minimum=None, maximum=None, mode='day', today=None, **kwargs)` |
| `DateInput` | `(label=None, value=None, format='%Y-%m-%d', locale='es', minimum=None, maximum=None, today=None, **kwargs)` |
| `TimeInput` | `(label=None, value=None, seconds=False, step=1, **kwargs)` |
| `DateTimeInput` | `(label=None, value=None, seconds=False, locale='es', today=None, **kwargs)` |
| `WeekInput` | `(label=None, value=None, locale='es', today=None, **kwargs)` |
| `MonthInput` | `(label=None, value=None, locale='es', today=None, **kwargs)` |
| `YearInput` | `(label=None, value=None, as_int=False, today=None, **kwargs)` |
| `WeekdayInput` | `(label=None, value=None, locale='es', short=True, **kwargs)` |
| `DateRangeInput` | `(label=None, value=None, locale='es', today=None, **kwargs)` |
| `Timer` | `(start=None, end=None, interactive=False, label=None, clock=<built-in function monotonic>, now=None, **kwargs)` |
| `Stopwatch` | `(label=None, value=None, clock=<built-in function monotonic>, on_lap=None, precision=1, max_laps=None, **kwargs)` |
| `Badge` | `(text, kind='info', color=None, **kwargs)` |
| `Tag` | `(text, kind='info', color=None, **kwargs)` |
| `StatusBadge` | `(value, options=None, **kwargs)` |
| `Alert` | `(message, kind='info', title=None, dismissible=False, **kwargs)` |
| `Link` | `(text, url=None, show_url=False, on_open=None, **kwargs)` |
| `Breadcrumbs` | `(items, separator=' › ', **kwargs)` |
| `EmptyState` | `(title='Sin datos', message=None, icon='∅', action=None, **kwargs)` |
| `ErrorPanel` | `(code=None, title='Algo salió mal', message=None, hint=None, **kwargs)` |
| `Spinner` | `(message='', style='dots', **kwargs)` |
| `Skeleton` | `(lines=3, **kwargs)` |
| `Code` | `(code, language=None, line_numbers=True, title=None, start=1, **kwargs)` |
| `MarkdownView` | `(text, **kwargs)` |
| `HtmlView` | `(html_text, **kwargs)` |
| `DetailView` | `(fields, columns=1, label_color=None, **kwargs)` |
| `Timeline` | `(events, **kwargs)` |
| `Stepper` | `(steps, current=0, layout='horizontal', descriptions=None, failed=None, **kwargs)` |
| `CommentList` | `(comments, **kwargs)` |
| `AttachmentList` | `(files, **kwargs)` |
| `Stat` | `(label, value, delta=None, trend=None, invert=False, suffix='', **kwargs)` |
| `LineChart` | `(series, height=8, labels=None, colors=None, y_format='{0:g}', legend=True, **kwargs)` |
| `StatusLine` | `(left='', center='', right='', kind=None, announce=True, color=None, **kwargs)` |
| `Tabs` | `(tabs, index=0, on_change=None, **kwargs)` |
| `Menu` | `(items, on_select=None, index=0, max_visible=None, **kwargs)` |
| `ContextMenu` | `(items, on_select=None, index=0, max_visible=None, **kwargs)` |
| `MenuButton` | `(label, items, **kwargs)` |
| `Pagination` | `(total, page_size=20, page=1, on_change=None, **kwargs)` |
| `Sidebar` | `(sections, collapsed=False, title=None, **kwargs)` |
| `TopBar` | `(title='', breadcrumbs=None, actions=None, status=None, color=None, **kwargs)` |
| `Toolbar` | `(buttons, gap=1, align='l', **kwargs)` |
| `Wizard` | `(steps, on_finish=None, validate=None, **kwargs)` |
| `Accordion` | `(sections, open=(0,), multiple=True, **kwargs)` |
| `Carousel` | `(slides, index=0, autoplay=None, **kwargs)` |
| `Tree` | `(data, expanded_depth=1, on_select=None, max_value_width=40, **kwargs)` |
| `CommandPalette` | `(commands, placeholder='Buscar…', max_visible=8, title='Comandos', **kwargs)` |
| `Split` | `(first, second, ratio=0.5, direction='horizontal', divider=True, minimum=8, **kwargs)` |
| `Stack` | `(children, direction='vertical', gap=0, widths=None, min_width=None, **kwargs)` |
| `VStack` | `(children, weights=None, min_heights=None, max_heights=None, gap=0, height=None, scrollbar=True, follow_focus=True, step=3, **kwargs)` |
| `GridView` | `(children, title=None, **kwargs)` |
| `AppShell` | `(content=None, sidebar=None, topbar=None, pages=None, sidebar_below=70, **kwargs)` |
| `SortControl` | `(fields, field=None, descending=False, on_change=None, **kwargs)` |
| `DataTable` | `(columns, rows=(), height=None, selectable=False, on_activate=None, on_select=None, zebra=True, page_size=None, status=True, empty='Sin registros', id_columns='auto', id_names=None, fill=False, **kwargs)` |
| `FilterBar` | `(fields=None, table=None, label=None, **kwargs)` |
| `EditableTable` | `(columns, rows=(), on_edit=None, name=None, **kwargs)` |
| `CatalogGrid` | `(items, min_width=24, on_select=None, card_height=6, image_height=None, image_method=None, image_headers=None, **kwargs)` |
| `Form` | `(fields, on_submit=None, on_cancel=None, submit_label='Guardar', cancel_label='Cancelar', columns=1, title=None, summary=True, min_column_width=None, **kwargs)` |
| `FormCell` | `(field, span=1, min_width=None)` |
| `ValidationSummary` | `(errors=None, title='Revisa estos campos', fields=None, on_select=None, **kwargs)` |
| `LoginForm` | `(on_login=None, title='Iniciar sesión', user_label='Usuario', **kwargs)` |
| `FilePreview` | `(path, max_lines=20, images=True, method=None, **kwargs)` |
| `Modal` | `(content, title=None, buttons=(), width=60, closable=True, on_close=None, **kwargs)` |
| `ConfirmDialog` | `(message, on_confirm=None, on_cancel=None, title='Confirmar', confirm_label='Aceptar', cancel_label='Cancelar', danger=False, **kwargs)` |
| `PromptDialog` | `(label, on_submit=None, value='', title=None, validators=None, **kwargs)` |
| `LoadingOverlay` | `(message='Cargando…', progress=None, **kwargs)` |
| `Popover` | `(content, title=None, width=40, **kwargs)` |
| `HelpLine` | `(default='', **kwargs)` |
| `Image` | `(source, alt=None, width=None, height=None, fit='contain', method=None, blocks=None, align='center', background=None, upscale=True, animate=False, caption=False, cell_size=None, focusable=False, on_open=None, headers=None, **kwargs)` |
| `ImageViewer` | `(images, index=0, fit='contain', method=None, headers=None, **kwargs)` |
