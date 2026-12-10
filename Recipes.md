# Recipes

Short, copy-paste answers. Every example runs as shown (flexablelib 3.7.18, no colour so the output is plain text).

```python
from flexablelib import Table, Card, Grid, GridCell
```

## A list of dicts (JSON, database rows) as a table

```python
people = [{'name': 'Ana', 'age': 28, 'city': 'Guadalajara'},
          {'name': 'Luis', 'age': 31},
          {'name': 'Marta', 'age': 45, 'city': 'CDMX'}]
print(Table.from_dicts(people, style_name='rounded'))
```

```text
╭───────┬─────┬─────────────╮
│ name  │ age │ city        │
├───────┼─────┼─────────────┤
│ Ana   │  28 │ Guadalajara │
│ Luis  │  31 │             │
│ Marta │  45 │ CDMX        │
╰───────┴─────┴─────────────╯
```

Columns are the union of all keys, in first-seen order; missing keys become empty cells.

## A dict as a vertical key/value table

```python
config = {'host': 'db.example.com', 'port': 5432, 'ssl': True, 'timeout': 2.5}
print(Table(rows=list(config.items()), headers=['Setting', 'Value'], style_name='single'))
```

```text
┌─────────┬────────────────┐
│ Setting │ Value          │
├─────────┼────────────────┤
│ host    │ db.example.com │
│ port    │ 5432           │
│ ssl     │ True           │
│ timeout │ 2.5            │
└─────────┴────────────────┘
```

Or with `Card`, which reads naturally for one record:

```python
print(Card(title='Connection', fields=config, style_name='rounded'))
```

```text
╭─ Connection ────────────╮
│ host     db.example.com │
│ port     5432           │
│ ssl      True           │
│ timeout  2.5            │
╰─────────────────────────╯
```

## Currency, percentages and thousands separators

```python
t = Table(rows=[['Rent', 12000.5, 0.4], ['Food', 4800, 0.16], ['Fun', 950.257, 0.032]],
          headers=['Item', 'Amount', 'Share'], style_name='single')
t.custom_format = {'Amount': lambda v: '${0:,.2f}'.format(v), 'Share': lambda v: '{0:.1%}'.format(v)}
print(t)
```

```text
┌──────┬────────────┬───────┐
│ Item │     Amount │ Share │
├──────┼────────────┼───────┤
│ Rent │ $12,000.50 │ 40.0% │
│ Food │  $4,800.00 │ 16.0% │
│ Fun  │    $950.26 │  3.2% │
└──────┴────────────┴───────┘
```

`custom_format` receives the original value, runs after the type formats, and the result is aligned as text, so make it right-aligned with `col_alignment={'Amount': 'r'}` if you want.

```python
t.col_alignment = {'Amount': 'r', 'Share': 'r'}
print(t)
```

```text
┌──────┬────────────┬───────┐
│ Item │     Amount │ Share │
├──────┼────────────┼───────┤
│ Rent │ $12,000.50 │ 40.0% │
│ Food │  $4,800.00 │ 16.0% │
│ Fun  │    $950.26 │  3.2% │
└──────┴────────────┴───────┘
```

## Highlight values (colour rules)

```python
t = Table(rows=[['Ana', 120.5], ['Luis', -30.25], ['Marta', 8]], headers=['Name', 'Delta'], style_name='rounded')
t.color_rule = lambda value, row, column: 'bold red' if column == 'Delta' and value < 0 else None
t.header_color = 'bold cyan'
t.use_colors = True
print(repr(t.compose().splitlines()[4]))        # Luis row, escapes visible
```

```text
'│ Luis  │\x1b[1;31m -30.25 \x1b[0m│'
```

Colour is only emitted to a terminal by default; leave `use_colors` alone in normal code. See [Colors](Colors).

## A table for a README, issue or chat

```python
t = Table(rows=[['flexablelib', 54, 'MIT'], ['other', 3, 'BSD']], headers=['Library', 'Styles', 'Licence'])
print(t.to_markdown())
```

```text
| Library     | Styles | Licence |
| :---------- | -----: | :------ |
| flexablelib |     54 | MIT     |
| other       |      3 | BSD     |
```

Or print it directly in the terminal with `style_name='markdown'`, `'psql'`, `'rst'` or `'org'`.

## A report for people who don't use a terminal

```python
t = Table(rows=[['Ana', 120.5], ['Luis', -30.25]], headers=['Name', 'Delta'])
t.to_html('report.html', title='Monthly report', paginate=50)
print(len(open('report.html').read()) > 1000)
```

```text
True
```

One file, no external requests: sort by clicking a header, filter as you type. Attach it to an email, or open it from a share.

## Spreadsheet with real numbers

```python
t.float_format = ',.2f'
t.to_excel('report.xlsx', sheet_name='Report')      # needs: pip install "flexablelib[excel]"
print(Table.from_excel('report.xlsx', sheet='Report').rows)
```

```text
[['Ana', 120.5], ['Luis', -30.25]]
```

## A total row

```python
t = Table(rows=[['Rent', 12000], ['Food', 4800], ['Total', 16800]], headers=['Item', 'Amount'], style_name='single')
t.footer_rows = 1
t.footer_color = 'bold'
t.add_divider(after_row=1)
print(t)
```

```text
┌───────┬────────┐
│ Item  │ Amount │
├───────┼────────┤
│ Rent  │  12000 │
│ Food  │   4800 │
├───────┼────────┤
│ Total │  16800 │
└───────┴────────┘
```

## Fit any terminal

```python
t = Table(rows=[['Ana', 'ana@example.com', 'Guadalajara, Jalisco', 28]],
          headers=['Name', 'Email', 'City', 'Age'], style_name='rounded')
t.column_priority = {'Email': 3, 'City': 2}       # hide these first
for width in (60, 36, 20):
    print(t.render(width))
```

```text
╭──────┬─────────────────┬──────────────────────┬─────╮
│ Name │ Email           │ City                 │ Age │
├──────┼─────────────────┼──────────────────────┼─────┤
│ Ana  │ ana@example.com │ Guadalajara, Jalisco │  28 │
╰──────┴─────────────────┴──────────────────────┴─────╯
╭──────┬─────╮
│ Name │ Age │
├──────┼─────┤
│ Ana  │  28 │
╰──────┴─────╯
╭──────┬─────╮
│ Name │ Age │
├──────┼─────┤
│ Ana  │  28 │
╰──────┴─────╯
```

`t.responsive = True` makes plain `print(t)` do the same using the real terminal width.

## Never break a log file

Colour is off when stdout is not a terminal, but `compose()` can be sent anywhere. Force it off explicitly when you write to a file:

```python
t = Table(rows=[['a', 1]], headers=['k', 'v'], style_name='ascii_rows')
t.use_colors = False
open('table.log', 'w').write(t.compose())
print(open('table.log').read())
```

```text
+---+---+
| k | v |
+---+---+
| a | 1 |
+---+---+
```

## Windows legacy consoles

Use an ASCII style so any code page works, or switch the console to UTF-8:

```python
Table(rows=[['a', 1]], headers=['k', 'v'], style_name='ascii_rounded')
```

```bash
chcp 65001
set PYTHONUTF8=1
```

## Page through a big result

```python
big = Table(rows=[[i, i ** 2] for i in range(1, 8)], headers=['n', 'square'], style_name='single')
pages = big.paginate(page_length=3, page_label=True)
print(len(pages))
print(pages[-1])
```

```text
3
   page 3/3
┌───┬────────┐
│ n │ square │
├───┼────────┤
│ 7 │     49 │
└───┴────────┘
```

## Show rows as they arrive

```python
import time

t = Table(headers=['step', 'result'], style_name='single')
t.column_min_width = {'result': 10}                # set floors for later, wider rows
for line in t.stream(([i, 'ok'] for i in range(3))):
    print(line)
    time.sleep(0)                                  # your slow work goes here
```

```text
┌──────┬────────────┐
│ step │ result     │
├──────┼────────────┤
│    0 │ ok         │
│    1 │ ok         │
│    2 │ ok         │
└──────┴────────────┘
```

## A dashboard: cards in a grid

```python
cards = [Card(title=name, fields={'Users': n}, style_name='rounded')
         for name, n in [('North', 1200), ('South', 980), ('East', 760)]]
print(Grid(cards, columns=3, min_width=16).render(width=60))
```

```text
╭─ North ────────╮  ╭─ South ────────╮  ╭─ East ─────────╮
│ Users  1200    │  │ Users  980     │  │ Users  760     │
╰────────────────╯  ╰────────────────╯  ╰────────────────╯
```

## Identifiers without thousands separators

```python
t = Table(rows=[[10234, 15000], [10235, 9800]], headers=['Folio', 'Total'], style_name='single')
t.int_format = ','
t.id_columns = 'auto'
print(t)
```

```text
┌───────┬────────┐
│ Folio │  Total │
├───────┼────────┤
│ 10234 │ 15,000 │
│ 10235 │  9,800 │
└───────┴────────┘
```

## Test your table output

Because rendering is deterministic, a golden-string assertion is the simplest test (this is how flexablelib tests itself). Set `use_colors=False` so the result does not depend on the terminal:

```python
def render_report(rows):
    t = Table(rows=rows, headers=['k', 'v'], style_name='ascii_rows')
    t.use_colors = False
    return t.compose()

assert render_report([['a', 1]]) == '''\
+---+---+
| k | v |
+---+---+
| a | 1 |
+---+---+'''
print('golden test passed')
```

```text
golden test passed
```

## A table inside a table

```python
inner = Table(rows=[['x', 1], ['y', 2]], headers=['k', 'v'], style_name='ascii_rows')
inner.use_colors = False
outer = Table(rows=[['Group A', inner]], headers=['Name', 'Details'], style_name='rounded')
print(outer)
```

```text
╭─────────┬───────────╮
│ Name    │ Details   │
├─────────┼───────────┤
│ Group A │ +---+---+ │
│         │ | k | v | │
│         │ +---+---+ │
│         │ | x | 1 | │
│         │ +---+---+ │
│         │ | y | 2 | │
│         │ +---+---+ │
╰─────────┴───────────╯
```

## A tiny terminal app in a test

```python
import flexablelib_components as C
from flexablelib_tui import App

app = App(body=C.Form([C.TextInput('Name', required=True)], submit_label='Save', cancel_label='Cancel'))
frame = app.run(keys=['A', 'n', 'a'], size=(40, 6))
assert 'Ana' in frame
print(frame)
```

```text
Name*                                   
› Ana_                                  
                                        
                    [ Cancel ]  [ Save ]
                                        
                                        
```

`App.run(keys=..., size=...)` is headless: assert on the returned frame.
