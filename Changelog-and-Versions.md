# Changelog and Versions

The complete history is the repository's [CHANGELOG.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CHANGELOG.md) (every release, with the reasoning behind each fix). Binary and source releases are on [PyPI](https://pypi.org/project/flexablelib/#history) and [GitHub Releases](https://github.com/Opus-Perpetuus/flexablelib/releases). This page is the map.

## Versioning

flexablelib follows [semantic versioning](https://semver.org):

- **major** — breaking changes (listed under *Changed (breaking)*, with migration notes);
- **minor** — new features and new optional packages;
- **patch** — bug fixes and documentation.

Within a major version, public `Table` attributes and methods are not removed or renamed without a `DeprecationWarning` in at least one earlier release. The four distributions — `flexablelib`, `flexablelib-tui`, `flexablelib-components`, `flexablelib-speedups` — are released together with **one version number**, so an extra always installs the matching release.

```python
from importlib.metadata import version

for name in ('flexablelib', 'flexablelib-tui', 'flexablelib-components', 'flexablelib-speedups'):
    print(name, version(name))
```

```text
flexablelib 3.7.18
flexablelib-tui 3.7.18
flexablelib-components 3.7.18
flexablelib-speedups 3.7.18
```

## The 3.x line

| Version | Date | Highlights |
| --- | --- | --- |
| 3.7.x | Nov – Dec 2026 | `ScrollView` follows focus, responsive `Form` grid, `GridView`, `StatusLine`; many rendering and export fixes (Unicode widths, Grid track minimums, colour handling in exports) |
| 3.6.0 | 2026-11-13 | `SignatureInput`, `Stopwatch`, `VStack`, pictures in `CatalogGrid`, image downloads with headers |
| 3.5.0 | 2026-11-12 | pictures in the terminal: kitty, iTerm2, sixel, Unicode blocks, ASCII, link fallbacks; dependency-free PNG/GIF/BMP/PPM decoding; C acceleration for pictures |
| 3.4.0 | 2026-11-12 | complete keyboard input (kitty protocol, Windows Console API), capability detection, `KeyMap`, mouse in every component, accessibility, identifier (folio) columns |
| 3.3.0 | 2026-11-12 | the optional packages: `flexablelib-tui` (`App`), `flexablelib-components` (80+ components), `flexablelib-speedups` (C frames); pinned grid cells |
| 3.2.0 | 2026-11-11 | grid tracks (`fr`, `%`, bounds), shared borders, sized grids, widgets, `Screen`, `Live` |
| 3.1.0 | 2026-11-11 | `Card`, `Grid`, responsive tables |
| 3.0.0 | 2026-11-10 | border styles renamed to describe how they look (old names still work with a `DeprecationWarning`); 54 styles |

## Upgrade notes

### To 3.0 — style names

Every border style has a new descriptive name (`sharp` → `single`, `round_edges` → `rounded_double_underline`, `pretty_columns` → `double_horizontal`, ...). The old names still work: setting one uses the new style and emits a `DeprecationWarning`; they are listed in `flexablelib.style_compositions.DEPRECATED_STYLE_NAMES` and will be removed in a future major release. The default style is `ascii_double_underline_open_header` (formerly `grid_eheader`; it looks the same). `table.possible_styles` lists only the new names. The full old → new table is in the 3.0.0 section of the [CHANGELOG](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CHANGELOG.md).

### To 2.3 — `None` is a missing cell

An explicit `None` displays `missing_value` (blank by default) instead of the text `None`. Store the string `'None'` for the literal word. See [Missing Values and Identifiers](Missing-Values-and-Identifiers).

### To 2.2 — exports follow the displayed table

`to_csv`, `to_markdown`, `to_html`, `to_rst`, `to_asciidoc`, `to_latex`, `to_excel` and `to_records` honour `sort_by`, `row_filter` and `hide_columns`, and the text formats hold the formatted strings (`float_format`, `leading_zeros`, ...). Before, they wrote every stored row in insertion order.

### To 2.1 — `Table.rows` is a copy

Editing `table.rows` in place no longer changes the table. Use `add_row` and `set_cell(row, column, value)` ([Tables and Columns](Tables-and-Columns)).

### From 3.2 to 3.3 — widgets moved

`ProgressBar`, `Sparkline`, `BarChart`, `StatusBar`, `KeyHints`, `LogView`, `Text`, `Rule`, `Screen` and `Live` now live in `flexablelib-tui`. Imports from `flexablelib` keep working; on a bare install a frozen copy loads with a one-time `DeprecationWarning`. Install `flexablelib[tui]` to remove it.

## 2.x and 1.x

The 2.x line (October – November 2026) added merges, decimal alignment, colours, readers and writers, responsive width handling and the C measurement extension, and renamed the project from *prettyTables* to *flexablelib* at 2.0. The 1.x releases are the original prettyTables. Version 2.0 is the first with the current package name; see the [CHANGELOG](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CHANGELOG.md) for every release.

## Find what changed in your version

```bash
pip install -U "flexablelib[all]"
python -c "import importlib.metadata as m; print(m.version('flexablelib'))"
```

then read the section for that version in the CHANGELOG, or compare releases on GitHub: `https://github.com/Opus-Perpetuus/flexablelib/compare/v3.7.17...v3.7.18`.
