# Quick Start

## Your first table

```python
from flexablelib import Table

table = Table(
    rows=[['Ana', 28, 1234.5], ['Luis', 31, 99.25], ['Marta', 45, 7.0]],
    headers=['Name', 'Age', 'Balance'],
)
print(table)
```

```text
+-----------------------+
| Name    Age   Balance |
+=======+=====+=========+
| Ana   |  28 | 1234.5  |
| Luis  |  31 |   99.25 |
| Marta |  45 |    7.0  |
+-------+-----+---------+
```

Numbers align on the decimal point, text on the left. With no `style_name` the table uses a plain ASCII style that works on every console.

## Pick a style

```python
table.style_name = 'rounded'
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

There are [54 styles](Styles-and-Themes): `single`, `double`, `rounded`, `markdown`, `psql`, `rst`, `org`, `borderless` and more.

## Add data in the other ways

Rows, columns, or alternating; an untitled column gets a name automatically.

```python
t = Table(style_name='rounded')
t.add_column('City', ['Guadalajara', 'Monterrey'])
t.add_column('Population (M)', [5.3, 5.3])
t.add_row(['CDMX', 9.2])
print(t)
print(t.shape, t.row_count, t.column_count)
```

```text
╭─────────────┬────────────────╮
│ City        │ Population (M) │
├─────────────┼────────────────┤
│ Guadalajara │            5.3 │
│ Monterrey   │            5.3 │
│ CDMX        │            9.2 │
╰─────────────┴────────────────╯
(3, 2) 3 2
```

## Show the row index

```python
t.show_index = True
t.index_start = 1
print(t)
```

```text
╭───┬─────────────┬────────────────╮
│ i │ City        │ Population (M) │
├───┼─────────────┼────────────────┤
│ 1 │ Guadalajara │            5.3 │
│ 2 │ Monterrey   │            5.3 │
│ 3 │ CDMX        │            9.2 │
╰───┴─────────────┴────────────────╯
```

## Format numbers

```python
t = Table(rows=[['Rent', 12000.5], ['Food', 4800], ['Fun', 950.257]],
          headers=['Item', 'Amount'], style_name='single')
t.float_format = ',.2f'
t.int_format = ','
print(t)
```

```text
┌──────┬───────────┐
│ Item │    Amount │
├──────┼───────────┤
│ Rent │ 12,000.50 │
│ Food │     4,800 │
│ Fun  │    950.26 │
└──────┴───────────┘
```

## Colour

Colour is emitted only when the output is a terminal (never with `NO_COLOR`). To see the escape sequences regardless, set `use_colors = True`:

```python
t = Table(rows=[['ok', 3], ['fail', 1]], headers=['Result', 'Count'], style_name='rounded')
t.header_color = 'bold white on blue'
t.border_color = 'cyan'
t.column_colors = {'Result': 'green'}
t.use_colors = True
print(repr(t.compose().splitlines()[1]))
```

```text
'\x1b[36m│\x1b[0m\x1b[1;37;44m Result \x1b[0m\x1b[36m│\x1b[0m\x1b[1;37;44m Count \x1b[0m\x1b[36m│\x1b[0m'
```

More in [Colors](Colors).

## Fit the terminal

```python
t = Table(rows=[['A very long description that will not fit', 'x']] * 2,
          headers=['Description', 'Flag'], style_name='rounded')
t.max_width = 30
t.overflow = 'wrap'
print(t)
```

```text
╭──────────────────┬──────╮
│ Description      │ Flag │
├──────────────────┼──────┤
│ A very long      │ x    │
│ description that │      │
│ will not fit     │      │
│ A very long      │ x    │
│ description that │      │
│ will not fit     │      │
╰──────────────────┴──────╯
```

`t.fit_terminal()` sets `max_width` to the current terminal width. `print(t)` uses the terminal width by default.

## Export

```python
t = Table(rows=[['Ana', 28], ['Luis', 31]], headers=['Name', 'Age'])
print(t.to_markdown())
print(t.to_csv())
print(t.to_records())
t.to_html('people.html')       # one self-contained page with sorting and filtering
```

```text
| Name | Age |
| :--- | --: |
| Ana  |  28 |
| Luis |  31 |
Name,Age
Ana,28
Luis,31

[{'Name': 'Ana', 'Age': 28}, {'Name': 'Luis', 'Age': 31}]
```

`to_excel`, `to_latex`, `to_rst` and `to_asciidoc` are there too: [Import and Export](Import-and-Export).

## Read data

```python
t = Table.from_dicts([{'name': 'Ana', 'age': 28}, {'name': 'Luis', 'age': 31}])
print(t)
t2 = Table.from_markdown('| a | b |\n|---|---|\n| 1 | 2.5 |\n')
print(t2.rows)
```

```text
+------------+
| name   age |
+======+=====+
| Ana  |  28 |
| Luis |  31 |
+------+-----+
[[1, 2.5]]
```

## A card and a grid

```python
from flexablelib import Card, Grid

ana = Card(title='Ana', fields={'Age': 28, 'City': 'Guadalajara'})
luis = Card(title='Luis', fields={'Age': 31, 'City': 'Monterrey'})
print(Grid([ana, luis], columns=2).render(width=64))
```

```text
╭─ Ana ───────────────────────╮  ╭─ Luis ──────────────────────╮
│ Age   28                    │  │ Age   31                    │
│ City  Guadalajara           │  │ City  Monterrey             │
╰─────────────────────────────╯  ╰─────────────────────────────╯
```

## A terminal app, headless

```python
import flexablelib_components as C
from flexablelib_tui import App

app = App(body=C.Button('Press me', on_press=lambda: app.notify('Pressed!')))
print(app.run(keys=['enter'], size=(40, 6)))
```

```text
[>Press me<]                            
                          +------------+
                          |ℹ Pressed!  |
                          +------------+
                                        
                                        
```

`app.run()` with no arguments starts the real interactive app; passing `keys=` and `size=` runs it without a terminal and returns the last frame. This needs `pip install "flexablelib[components]"`.

## Where next

- Everything about tables: [Tables and Columns](Tables-and-Columns)
- Layouts: [Layout and Grid](Layout-and-Grid)
- Copy-paste solutions: [Recipes](Recipes)
