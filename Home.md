# flexablelib wiki

> **Language:** this wiki is written in English, like the project README. The terminal-application packages ship some default interface texts in Spanish (the help dialog, screen-reader roles, default dialog buttons); almost all of them are constructor arguments (`locale='en'`, `submit_label=...`, `placeholder=...`) — see [FAQ and Troubleshooting](FAQ-and-Troubleshooting#why-are-some-interface-texts-in-spanish).

**flexablelib** (Flexible Table Library, formerly *prettyTables*) turns rows and columns into readable tables for terminals, logs, reports and docs. It has **no runtime dependencies**, ships prebuilt wheels with an optional C speed-up, and the same package family builds full interactive terminal applications.

```python
from flexablelib import Table

table = Table(
    rows=[['Ana', 28, 1234.5], ['Luis', 31, 99.25], ['Marta', 45, 7.0]],
    headers=['Name', 'Age', 'Balance'],
    style_name='rounded',
)
print(table)
```

```text
╭───────┬─────┬─────────╮
│ Name  │ Age │ Balance │
├───────┼─────┼─────────┤
│ Ana   │  28 │ 1234.5  │
│ Luis  │  31 │   99.25 │
│ Marta │  45 │    7.0  │
╰───────┴─────┴─────────╯
```

| | |
| --- | --- |
| PyPI | <https://pypi.org/project/flexablelib/> |
| Source | <https://github.com/Opus-Perpetuus/flexablelib> |
| Issues | <https://github.com/Opus-Perpetuus/flexablelib/issues> |
| Licence | MIT |
| Python | 3.8 – 3.14 on Linux, Windows and macOS |
| Typed | ships `py.typed` (PEP 561) |

## Start here

1. [Installation](Installation) — `pip install flexablelib`, the extras, the optional C code.
2. [Quick Start](Quick-Start) — your first table, colours, exports in five minutes.
3. [Recipes](Recipes) — copy-paste answers to common jobs.
4. [FAQ and Troubleshooting](FAQ-and-Troubleshooting) — Windows consoles, alignment, colour, wheels.

## The four packages

| Package | Import | What it is |
| --- | --- | --- |
| `flexablelib` | `import flexablelib` | the core: `Table`, `Card`, `Grid`, readers/writers. No dependencies. |
| `flexablelib-tui` | `import flexablelib_tui` | `App`, keyboard and mouse input, focus, dialogs, `Live`, accessibility. Pure Python. |
| `flexablelib-components` | `import flexablelib_components` | 80+ ready-made terminal components, pictures. Pure Python. |
| `flexablelib-speedups` | `import flexablelib_speedups` | C code for interface frames and pictures. Optional. |

All four are released together with the same version number.

## Guide pages

**Tables**

- [Tables and Columns](Tables-and-Columns) — building, formats, alignment, widths, overflow, merges, sorting, filtering, pagination, streaming, transposing.
- [Styles and Themes](Styles-and-Themes) — the 54 border styles and the 15 colour themes.
- [Colors](Colors) — colour specs, attributes, rules, `NO_COLOR` and `FORCE_COLOR`.
- [Unicode and Widths](Unicode-and-Widths) — CJK, emoji, combining marks and ANSI.
- [Missing Values and Identifiers](Missing-Values-and-Identifiers) — `None`, `missing_value`, folios and IDs.

**Layout and output**

- [Layout and Grid](Layout-and-Grid) — `Card`, responsive tables, `Grid`, widgets, `Screen`, `Live`.
- [Import and Export](Import-and-Export) — CSV, Markdown, HTML, Excel, LaTeX, RST, AsciiDoc, records, pandas.
- [Images](Images) — pictures in the terminal.

**Terminal applications**

- [TUI and Widgets](TUI-and-Widgets) — `App`, keys, mouse, bindings, headless runs.
- [Components](Components) — the component catalogue.
- [Accessibility](Accessibility) — keyboard only, no colour, screen readers, themes, audit.

**Reference and project**

- [Performance and C Backend](Performance-and-C-Backend)
- [API Reference](API-Reference)
- [Recipes](Recipes)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- [Contributing](Contributing) · [Changelog and Versions](Changelog-and-Versions)

## Conventions in this wiki

Every Python example on these pages was executed against **flexablelib 3.7.18** and the output shown is what it printed (with `NO_COLOR=1` and an 80-column terminal, so no escape sequences appear). Examples that need an optional extra say so.

## Community

- Be kind: [Code of Conduct](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CODE_OF_CONDUCT.md).
- Report a bug or ask for a feature: [new issue](https://github.com/Opus-Perpetuus/flexablelib/issues/new/choose).
- Send a fix: [CONTRIBUTING.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CONTRIBUTING.md) and the [Contributing](Contributing) page.
- Security: [SECURITY.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/SECURITY.md).
