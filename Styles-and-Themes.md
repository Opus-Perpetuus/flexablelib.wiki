# Styles and Themes

## Border styles

A *style* is the set of characters used to draw the frame, the header rule and the row separators. flexablelib has **54** of them, stored as data in `flexablelib/style_compositions.py`.

```python
from flexablelib import Table

print(len(Table().possible_styles))
print(', '.join(Table().possible_styles[:8]), '...')
```

```text
54
borderless_compact_header_gap, borderless_compact, borderless, single, single_rows, single_double_underline_rows, single_double_underline_rows_open_header, single_double_underline_open_body ...
```

Choose one with `style_name`, in the constructor or later:

```python
t = Table(rows=[['Ana', 28], ['Luis', 31]], headers=['Name', 'Age'], style_name='double')
print(t)
t.style_name = 'markdown'
print(t)
```

```text
+------------+
| Name   Age |
+======+=====+
| Ana  |  28 |
| Luis |  31 |
+------+-----+
| Name | Age |
|------|-----|
| Ana  |  28 |
| Luis |  31 |
```

Each style is rendered in the [Style Gallery](Style-Gallery). The names follow a pattern:

| Name part | Meaning |
| --- | --- |
| `single`, `double`, `rounded`, `dashed`, `dotted`, `tilde`, `ascii` | the line characters |
| `_rows` | a rule between every row |
| `_open`, `_open_header`, `_open_body` | frame left open (no outer edge, or no edge around the header/body) |
| `_double_underline` | a double rule under the header |
| `double_header`, `double_frame`, `double_horizontal` | double lines only for the header, the frame or the horizontal rules |
| `lines_*`, `underlined_*` | rules only (no verticals) |
| `markdown`, `markdown_aligned`, `org`, `psql`, `rst` | text formats you can paste into other tools |
| `borderless*` | no lines at all |

### Old style names

Style names changed in 3.0.0 to describe how each looks. The old names (`sharp`, `modern_rounded`, `pretty_columns` ...) still work: they select the new style and emit a `DeprecationWarning`; the mapping is in `flexablelib.style_compositions.DEPRECATED_STYLE_NAMES` and in [Changelog and Versions](Changelog-and-Versions). `table.possible_styles` lists only the current names.

### Pick by environment

| You need | Use |
| --- | --- |
| a console that cannot show box drawing (Windows legacy code pages, some CI logs) | `ascii_rows`, `ascii_rounded`, `psql`, `markdown`, `rst`, `org` |
| something that pastes into GitHub, Slack or a README | `markdown` or `markdown_aligned` |
| the nicest default for modern terminals | `rounded`, `single` |
| maximum density | `borderless_compact` |

### Hiding or showing lines

The style sets the defaults; you can still override them per table with `hrules`, `vrules`, `cell_padding`, `show_margin`, `add_divider` and `border_text` — see [Tables and Columns](Tables-and-Columns#borders-rules-and-styles).

### Cards use the same styles

`Card(style_name='rounded')` accepts every name above, and a `Grid` has its own border options (`'single'`, `'rounded'`, `'double'`, `'heavy'`, `'ascii'`): see [Layout and Grid](Layout-and-Grid).

### Add a style

Styles are data. Add one in `flexablelib/style_compositions.py`, regenerate `style_examples.md` and add the name to the style tests — [Contributing](Contributing) and `ARCHITECTURE.md` explain the fields.

## Themes

A *theme* is a named bundle of a style plus header, border and zebra colours:

```python
t = Table(rows=[['ok', 3], ['fail', 1], ['skip', 0]], headers=['Result', 'Count'])
t.apply_theme('ocean')          # returns the table, so calls chain
print(t.style_name, t.header_color, t.border_color)
print(sorted(Table.THEMES))
```

```text
rounded bold #7fdbff #0074d9
['autumn', 'contrast', 'dark', 'ember', 'forest', 'markdown', 'matrix', 'midnight', 'mono', 'neon', 'ocean', 'plain', 'report', 'slate', 'solarized']
```

| Theme | Style | Header | Border | Zebra |
| --- | --- | --- | --- | --- |
| `plain` | `borderless_compact_header_gap` | — | — | — |
| `dark` | `rounded` | `bold cyan` | `dim` | `on #2a2a2a` |
| `midnight` | `single` | `bold white` | `blue` | `('', 'on #1a1a2e')` |
| `matrix` | `ascii_rows` | `bold green` | `green` | `dim green` |
| `report` | `lines_ascii_double` | `bold` | — | — |
| `markdown` | `markdown` | — | — | — |
| `ocean` | `rounded` | `bold #7fdbff` | `#0074d9` | `('', 'on #001f3f')` |
| `solarized` | `single` | `bold #268bd2` | `#586e75` | `('', 'on #073642')` |
| `neon` | `double_frame_rows` | `bold magenta` | `cyan` | `('', 'on #1a0033')` |
| `mono` | `lines_ascii` | `bold` | `dim` | `dim` |
| `autumn` | `rounded` | `bold #d75f00` | `#af5f00` | `('', 'on #3a1f00')` |
| `contrast` | `ascii_rows` | `bold reverse` | `bold` | `('', 'reverse')` |
| `forest` | `single_rows` | `bold #87d787` | `#005f00` | `('', 'on #002200')` |
| `ember` | `double_frame_rows` | `bold #ffaf00` | `#d70000` | `('', 'on #2a0000')` |
| `slate` | `psql` | `bold #a8a8a8` | `#6c6c6c` | `('', 'on #303030')` |

`plain` and `markdown` switch colour off (`use_colors=False`); the rest follow the automatic rule (a terminal, no `NO_COLOR`). An unknown theme name raises `ValueError` listing the valid ones. Because a theme only sets ordinary attributes, you can apply one and then change anything:

```python
t.apply_theme('dark')
t.header_color = 'bold magenta'
print(t.style_name, t.header_color)
```

```text
rounded bold magenta
```

`Card(theme='ocean')` and `Card.apply_theme(name)` take the same themes. For the terminal-application themes (`high-contrast`, colour-blind palettes) see [Accessibility](Accessibility).
