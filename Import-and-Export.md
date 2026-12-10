# Import and Export

Since 2.2.0 every export writes the table **as `print(table)` shows it**: rows in `sort_by` order (with `sort_reverse`), `row_filter` applied, `hide_columns` left out, and the text formats hold the formatted strings (`float_format`, `int_format`, `leading_zeros`, `custom_format`, `strip_cells`) without padding or colour. Empty cells are empty strings.

| Writer | Needs | Output |
| --- | --- | --- |
| `to_csv` | — | CSV text or file |
| `to_markdown` | — | GitHub-flavoured pipe table |
| `to_html` | — | one self-contained page with sorting, filtering and paging |
| `to_excel` | `flexablelib[excel]` (openpyxl) | `.xlsx` workbook |
| `to_latex` | — | `tabular` environment |
| `to_rst` | — | reStructuredText grid table |
| `to_asciidoc` | — | AsciiDoc `|===` table |
| `to_records` | — | list of dicts |

| Reader | Needs |
| --- | --- |
| `Table.from_csv`, `from_markdown`, `from_html`, `from_dicts`, `from_records` | — (standard library) |
| `Table.from_excel` | `flexablelib[excel]` |
| `Table.from_pandas` | `flexablelib[pandas]` |

```python
from flexablelib import Table

t = Table(rows=[['Ana & co', 28, 1234.5], ['Luis_x', 31, 99.25], ['Marta', None, 7]],
          headers=['Name', 'Age', 'Balance'], style_name='rounded')
t.float_format = ',.2f'
```

## CSV

`to_csv(target=None, include_index=False, delimiter=',', encoding='utf-8', dialect=None, quoting=None, quotechar=None, escapechar=None, doublequote=None, lineterminator=None, skipinitialspace=None, strict=None)`. With no target it returns the CSV string; colour is always stripped.

```python
print(t.to_csv())
print(t.to_csv(delimiter=';'))
t.to_csv('people.csv')                      # a path or an open handle
```

```text
Name,Age,Balance
Ana & co,28,"1,234.50"
Luis_x,31,99.25
Marta,,7

Name;Age;Balance
Ana & co;28;1,234.50
Luis_x;31;99.25
Marta;;7
```

`Table.from_csv(source, parse_numbers=True, has_header=True, delimiter=',', encoding='utf-8', dialect=None, ...)` reads a path or handle. Numeric-looking text is converted (a column left as strings would be left-aligned); pass `parse_numbers=False` to keep the text exactly as written.

```python
import io
print(Table.from_csv('people.csv').rows)
back = Table.from_csv(io.StringIO('a;b\n1;2.5\n'), delimiter=';')
print(back.rows)
print(Table.from_csv(io.StringIO('1,2\n3,4\n'), has_header=False).headers)
```

```text
[['Ana & co', 28, '1,234.50'], ['Luis_x', 31, 99.25], ['Marta', '', 7]]
[[1, 2.5]]
['column 1', 'column 2']
```

## Markdown

```python
print(t.to_markdown())
print(t.to_markdown(align=False))
```

```text
| Name     | Age |  Balance |
| :------- | --: | -------: |
| Ana & co |  28 | 1,234.50 |
| Luis_x   |  31 |    99.25 |
| Marta    |     |        7 |
| Name | Age | Balance |
| ---- | --- | ------- |
| Ana & co | 28  | 1,234.50 |
| Luis_x | 31  | 99.25   |
| Marta |     | 7       |
```

`align=True` pads the columns and encodes alignment in the separator row (`:---`, `---:`). `from_markdown` reads it back:

```python
md = Table.from_markdown(t.to_markdown())
print(md.rows)
```

```text
[['Ana & co', 28, '1,234.50'], ['Luis_x', 31, 99.25], ['Marta', '', 7]]
```

For a Markdown *look* in the terminal use the `markdown` or `markdown_aligned` style ([Styles and Themes](Styles-and-Themes)). A literal `|` in a cell is escaped as `\|`.

## HTML

`to_html(target=None, title='Table', paginate=25, include_index=False, searchable=True, encoding='utf-8')` writes **one self-contained file**: inline CSS and JavaScript, no external requests, so it works offline and from `file://`. The page sorts by clicking a header, filters as you type (`searchable=True`) and pages through rows (`paginate` is the page size; `0` / `None` put everything on one page). Cell colours and attributes from your colour specs become CSS.

```python
html = t.to_html(title='People', paginate=10)
print(html[:60].replace('\n', ' '))
print(len(html) > 1000, '<table' in html)
t.to_html('people.html', title='People')
print(Table.from_html('people.html').rows)
```

```text
<!DOCTYPE html> <html lang="en"> <head> <meta charset="utf-8
True True
[['Ana & co', 28, '1,234.50'], ['Luis_x', 31, 99.25], ['Marta', '', 7]]
```

`Table.from_html(source, index=0, parse_numbers=True, encoding='utf-8')` takes markup, a path or an open handle; `index` picks the table when a document has several. It uses the standard-library parser.

Cell text is escaped. Report any case where untrusted cell content can inject markup or script ([SECURITY.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/SECURITY.md)).

## Excel

```python
t.to_excel('people.xlsx', sheet_name='People', include_index=False, autofit=True, freeze_header=True)
Table.from_excel('people.xlsx', sheet='People', has_header=True)
```

Requires `pip install "flexablelib[excel]"`. Numbers are written as numbers; simple format specs (`',d'`, `'.2f'`, `'.1%'`, `'{:,.2f}'` ...) become the cell's Excel number format, identifier columns get no thousands format, merged regions become real Excel merges, and colours become fills and fonts. `from_excel` restores merges as `merge_cells` regions.

With openpyxl installed you can check what was written:

```python
from openpyxl import load_workbook

t.to_excel('people.xlsx', sheet_name='People')
sheet = load_workbook('people.xlsx')['People']
print([[c.value for c in row] for row in sheet.iter_rows()])
print(sheet['C2'].number_format)
print(Table.from_excel('people.xlsx', sheet='People').rows)
```

```text
[['Name', 'Age', 'Balance'], ['Ana & co', 28, 1234.5], ['Luis_x', 31, 99.25], ['Marta', None, 7]]
#,##0.00
[['Ana & co', 28, 1234.5], ['Luis_x', 31, 99.25], ['Marta', '', 7]]
```

## LaTeX

`to_latex(include_index=False)` renders a `tabular` and escapes LaTeX special characters (`& _ % $ # { } ~ ^ \ |`). A `[` or `*` that starts a row is wrapped in braces (`{[}`, `{*}`) so LaTeX does not read it as an optional argument after `\\`. Column alignment (`l`, `r`) follows the table's alignment.

```python
print(t.to_latex())
print(Table(rows=[['[x', 'a'], ['*y', 'b']], headers=['h', 'i']).to_latex())
```

```text
\begin{tabular}{lrr}
\hline
Name & Age & Balance \\
\hline
Ana \& co & 28 & 1,234.50 \\
Luis\_x & 31 & 99.25 \\
Marta &  & 7 \\
\hline
\end{tabular}
\begin{tabular}{ll}
\hline
h & i \\
\hline
{[}x & a \\
{*}y & b \\
\hline
\end{tabular}
```

Add `\usepackage{booktabs}` styling yourself if you prefer; the output is plain `\hline` rules so it compiles with any LaTeX.

## reStructuredText and AsciiDoc

```python
print(t.to_rst())
print(t.to_asciidoc())
```

```text
+----------+-----+----------+
| Name     | Age | Balance  |
+==========+=====+==========+
| Ana & co | 28  | 1,234.50 |
+----------+-----+----------+
| Luis_x   | 31  | 99.25    |
+----------+-----+----------+
| Marta    |     | 7        |
+----------+-----+----------+
|===
| Name | Age | Balance
| Ana & co | 28 | 1,234.50
| Luis_x | 31 | 99.25
| Marta |  | 7
|===
```

## Records, dicts and pandas

`to_records()` keeps the stored Python values (numbers stay numbers, gaps are `None`) in display order; `to_records(formatted=True)` gives the printed strings (a missing cell stays `None`).

```python
print(t.to_records())
print(t.to_records(formatted=True))
print(Table.from_dicts([{'name': 'Ann'}, {'name': 'Bob', 'age': 41}]).rows)
print(Table.from_records([[1, 2], [3, 4]], headers=['x', 'y']).rows)
```

```text
[{'Name': 'Ana & co', 'Age': 28, 'Balance': 1234.5}, {'Name': 'Luis_x', 'Age': 31, 'Balance': 99.25}, {'Name': 'Marta', 'Age': None, 'Balance': 7}]
[{'Name': 'Ana & co', 'Age': '28', 'Balance': '1,234.50'}, {'Name': 'Luis_x', 'Age': '31', 'Balance': '99.25'}, {'Name': 'Marta', 'Age': None, 'Balance': '7'}]
[['Ann', ''], ['Bob', 41]]
[[1, 2], [3, 4]]
```

`from_dicts` takes the union of all keys in first-seen order, so records with different keys still line up.

```python
import pandas as pd

df = pd.DataFrame({'city': ['GDL', 'MTY'], 'pop': [5.3, 5.3]})
print(Table.from_pandas(df, style_name='rounded'))
print(pd.DataFrame(t.to_records()))
```

```text
╭──────┬─────╮
│ city │ pop │
├──────┼─────┤
│ GDL  │ 5.3 │
│ MTY  │ 5.3 │
╰──────┴─────╯
       Name   Age  Balance
0  Ana & co  28.0  1234.50
1    Luis_x  31.0    99.25
2     Marta   NaN     7.00
```

`from_pandas(dataframe, include_index=False, **options)` accepts a `DataFrame` or `Series`; `**options` are `Table` attributes (`style_name`, `float_format`, ...).

## Round trips

`table.rows` is a copy of the stored data, in insertion order with `None` in empty cells; it does not change with sorting or filtering, and editing it does not change the table. Use `add_row` and `set_cell(row, column, value)`. Text formats deliver everything as strings; `parse_str_numbers = True` converts numeric-looking text so it aligns as numbers (the readers turn it on). Values with leading zeros are left alone, so `'007'` stays a string.

```python
a = Table(rows=[[924.87], [None], [1.25]])
b = Table(rows=a.rows)
assert a.compose() == b.compose()
print(a.rows)
```

```text
[[924.87], [None], [1.25]]
```
