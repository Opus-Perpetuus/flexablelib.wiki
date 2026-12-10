# FAQ and Troubleshooting

## Install and import

### `pip install flexablelib` compiled something / failed to build

Prebuilt wheels exist for CPython 3.8 – 3.14 on Linux (x86_64 and aarch64, glibc and musl), Windows x64 and macOS (Apple silicon and Intel). On any other platform pip builds the C extension from the source distribution; **without a compiler the install still succeeds and everything runs in pure Python**. Check what you got:

```python
from flexablelib.fast import implementation
from flexablelib import _frames

print(implementation(), _frames.BACKEND)
```

```text
C extension c
```

`'pure Python'` / `'python'` is fine functionally — see [Performance and C Backend](Performance-and-C-Backend) for the speed difference.

### `ImportError: ... flexablelib[tui]` / `ModuleNotFoundError: flexablelib_components`

`App`, `Component`, `ScrollView` and the components are separate distributions installed by extras: `pip install "flexablelib[tui]"` or `pip install "flexablelib[components]"` (or `[all]`). Quote the brackets in zsh.

### A `DeprecationWarning` about widgets when importing `ProgressBar`, `Screen`, `Live`

Since 3.3.0 those live in `flexablelib-tui`. Imports from `flexablelib` keep working (a frozen 3.2.0 copy loads on a bare install and warns once). Install `flexablelib[tui]` to get the maintained versions and silence the warning.

### `from_excel` / `to_excel` / `from_pandas` raise an error about a missing package

Those need `pip install "flexablelib[excel]"` (openpyxl) or `"flexablelib[pandas]"`. The core stays dependency-free.

### Which Python versions are supported?

3.8 – 3.14, tested on Linux, Windows and macOS in CI.

## Output looks wrong

### Box-drawing characters show as `?`, `â”€` or boxes (Windows)

The console is not UTF-8. Run `chcp 65001` and set `PYTHONUTF8=1` (PowerShell: `$env:PYTHONUTF8=1`), or use Windows Terminal. Alternatively choose an ASCII style that needs no UTF-8: `ascii_rows`, `ascii_rounded`, `psql`, `markdown`, `rst`.

### Columns drift out of line with emoji or CJK text

flexablelib measures terminal columns (wide characters count 2, combining marks 0, escape codes 0), so alignment is right *if your terminal agrees*. Terminals and fonts disagree on some emoji (variation selectors, flags, ZWJ sequences). Test with the terminal you target; use a font that renders each emoji in the width the terminal assigns; see [Unicode and Widths](Unicode-and-Widths).

### Numbers are left-aligned and not decimal-aligned

They are strings. Text formats (CSV, Markdown, HTML) deliver everything as strings; the readers convert for you, and for your own data set `table.parse_str_numbers = True`. Values with leading zeros stay strings on purpose (`'007'`).

```python
from flexablelib import Table

rows = [['a', '1.5'], ['b', '22.25']]
t = Table(rows=rows, headers=['k', 'v'], style_name='single')
print(t)
t.parse_str_numbers = True
print(t)
```

```text
┌───┬───────┐
│ k │ v     │
├───┼───────┤
│ a │ 1.5   │
│ b │ 22.25 │
└───┴───────┘
┌───┬───────┐
│ k │     v │
├───┼───────┤
│ a │  1.5  │
│ b │ 22.25 │
└───┴───────┘
```

### `1,281` — my folio / ID got thousands separators

Mark identifier columns: `table.id_columns = 'auto'` (by name) or `['Folio']`. See [Missing Values and Identifiers](Missing-Values-and-Identifiers).

### `None` shows as blank, not `None`

By design since 2.3.0: set `table.missing_value = '-'` (or `'None'` if you really want the word).

### The table is wider than my terminal

Set `table.max_width` (or `table.fit_terminal()`) and choose `overflow='wrap'` or `'ellipsis'`; or use `table.render(width)` / `responsive=True` so low-priority columns are hidden and finally cards are shown. See [Layout and Grid](Layout-and-Grid#responsive-tables).

### The table is shown with a plain `+---+` style, not the one I expected

The default `style_name` is a plain ASCII style that works everywhere. Pick a style explicitly ([Styles and Themes](Styles-and-Themes)).

### Editing `table.rows` changed nothing

`rows` is a copy. Use `add_row`, `set_cell(row, column, value)` or build a new `Table`.

### My `sort_by` / `row_filter` is ignored by `table.rows`

They affect the displayed table and every export, not the stored data (`rows` is the data in insertion order). Use `to_records()` for the view as displayed.

### A title with `title_position='border'` shows above the table

A border title never covers a corner or column junction. When no stretch of rule is long enough, or the style has no top rule, it is drawn above. Use a wider table, a shorter title or `title_align`.

## Colour

### There is no colour when I pipe or redirect output

By design: colour is emitted only to a terminal, never when `NO_COLOR` is set. Force it with `table.use_colors = True` or the environment variable `FORCE_COLOR=1|2|3`.

### There are escape sequences (`␛[31m`) in my log file / email / HTML

Set `table.use_colors = False` (or `NO_COLOR=1`) when the output goes to a file. `to_csv`, `to_markdown`, `to_rst` and the other text exports never contain colour.

### `unknown colour: 'default'` (or another name)

Specs are names (`red`, `bright_blue`), attributes (`bold`, `reverse`), 256-colour indexes (`208`, `'color:208'`), hex (`'#ff8800'`) or grey levels (`'grey50'`), combined with `on` for backgrounds: `'bold white on blue'`. See [Colors](Colors).

### Colours look different in the HTML / Excel export

Exports translate specs to CSS and Excel fills; the 16 ANSI colours get fixed readable hex values rather than your terminal theme's palette.

## Terminal applications

### Why are some interface texts in Spanish?

flexablelib started in Spanish-speaking projects, so some **defaults** are Spanish: the F1 help dialog, screen-reader roles and states (`lang='es'`), `Form` buttons (`Guardar` / `Cancelar`), calendar names (`locale='es'`), `DataTable(empty='Sin registros')`, `Select(placeholder='Selecciona…')`. Almost all of them are constructor arguments: `Form(..., submit_label='Save', cancel_label='Cancel')`, `Calendar(locale='en')`, `DateInput(locale='en')`, `ConfirmDialog(..., confirm_label=..., cancel_label=...)`, `App(lang='en')` for roles and states. The `Table`, `Card`, `Grid` and widgets print only what you give them.

### `app.run()` prints garbage when I pipe it

`App` expects a terminal. For tests, docs and CI use the headless form: `app.run(keys=[...], size=(80, 24))` returns the last frame as a string.

### Keys like Ctrl+Enter or Ctrl+I do not arrive

Legacy terminals cannot tell them apart from Enter / Tab. `Terminal(keyboard='auto')` negotiates the kitty keyboard protocol or xterm `modifyOtherKeys` when the terminal supports them; `python examples/keys.py` shows exactly what your terminal sends.

### Screen reader reads box drawing, or the screen redraws constantly

Use `App(screen_reader=True)` (or `FLEXABLELIB_SCREEN_READER=1`) for linear text with announcements, and `reduced_motion=True` to stop animation. See [Accessibility](Accessibility).

### Pictures do not appear

Run `flexablelib_tui.detect_graphics().summary()` to see what your terminal supports. Under tmux, kitty pictures need `set -g allow-passthrough on`; JPEG/WebP need `pip install "flexablelib[images]"`; over SSH without a display the library shows a warning rather than opening anything. Force a method with `FLEXABLELIB_IMAGE=half`. See [Images](Images).

## Performance

### It feels slow on a very large table

Install a wheel (not a source build without compiler): `implementation()` should say `C extension`. Use `paginate()` or `stream()` instead of one giant string, and `overflow='ellipsis'` instead of wrapping. In an `App`, install `flexablelib[speed]`.

## Project

### How do I report a bug or ask for a feature?

Use the [issue forms](https://github.com/Opus-Perpetuus/flexablelib/issues/new/choose). Include the smallest script that reproduces the problem, the output you got and expected, and the output of:

```python
import sys
import flexablelib
from importlib.metadata import version
from flexablelib.fast import implementation

print(version('flexablelib'), sys.version.split()[0], implementation())
```

```text
3.7.18 3.13.5 C extension
```

### How do I report a security problem?

Privately, through [GitHub security advisories](https://github.com/Opus-Perpetuus/flexablelib/security/advisories/new) — see [SECURITY.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/SECURITY.md).

### Is the API stable?

flexablelib follows [semantic versioning](https://semver.org): within 3.x, public `Table` attributes and methods are not removed or renamed without a deprecation period. New features arrive in minor and patch releases; see [Changelog and Versions](Changelog-and-Versions).

### What was it called before?

`prettyTables` (versions before 2.0). The repository path may still say so in old links.

### How does it compare with tabulate, prettytable and rich?

[The comparison](https://github.com/Opus-Perpetuus/flexablelib/blob/main/docs/COMPARISON.md) covers 89 libraries. In short: flexablelib is a dependency-free, table-focused library with styling, merges and I/O in one place; rich is a full terminal-rendering toolkit; tabulate covers many more markup dialects.
