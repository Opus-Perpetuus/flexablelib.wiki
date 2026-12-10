# Missing Values and Identifiers

## Missing cells

An explicit `None`, a padded absent cell and the `table.missing` sentinel are all *missing cells*. They display `table.missing_value`, which is blank by default (changed in 2.3.0: before that an explicit `None` printed the text `None`).

```python
from flexablelib import Table

t = Table(rows=[['Ana', 28.5], ['Luis', None], ['Marta']], headers=['Name', 'Score'], style_name='rounded')
print(t)
t.missing_value = '?'              # or Table(..., missing_val='?')
print(t)
```

```text
╭───────┬───────╮
│ Name  │ Score │
├───────┼───────┤
│ Ana   │  28.5 │
│ Luis  │       │
│ Marta │       │
╰───────┴───────╯
╭───────┬───────╮
│ Name  │ Score │
├───────┼───────┤
│ Ana   │  28.5 │
│ Luis  │     ? │
│ Marta │     ? │
╰───────┴───────╯
```

- Store the string `'None'` if you need the literal word.
- An empty string stays an empty string; nothing is parsed from text.
- The same rules apply to `print(table)`, `compose()`, `paginate()`, `stream()` and `transpose()`/`rotate()`, in every style.
- Missing cells do not turn numeric columns into text: decimal alignment is preserved, and `overflow='wrap'` does not split floats because a column contains `None`.
- `set_cell(row, column, table.missing)` empties a cell.

### Raw data keeps the gaps

`table.rows`, `to_records()` and the exports keep `None` for gaps (file formats may encode them as empty fields); even `to_records(formatted=True)` keeps a missing cell as `None` rather than exporting the display placeholder as data.

```python
t = Table(rows=[[924.87], [None], [1.25]])
assert Table(rows=t.rows).compose() == t.compose()
assert t.rows == [[924.87], [None], [1.25]]
t.missing_value = '?'
print(t.to_records())
```

```text
[{'column 1': 924.87}, {'column 1': None}, {'column 1': 1.25}]
```

## Hiding empty rows and columns

```python
t = Table(rows=[['a', None, 1], [None, None, None], ['b', None, 2]], headers=['x', 'y', 'z'], style_name='single')
print(t)
t.suppress_empty = True            # hide both empty rows and empty columns
print(t)
print(t.empty_rows_i, t.empty_columns_i)
```

```text
┌───┬───┬───┐
│ x │ y │ z │
├───┼───┼───┤
│ a │   │ 1 │
│   │   │   │
│ b │   │ 2 │
└───┴───┴───┘
┌───┬───┐
│ x │ z │
├───┼───┤
│ a │ 1 │
│ b │ 2 │
└───┴───┘
[1] [1]
```

`show_empty_rows` and `show_empty_columns` hide one kind only.

## Identifier columns

A folio, an ID, a postal code or a year is an integer but not a quantity: `1,281` reads as "one thousand two hundred eighty-one", and a folio should read `1281`. Since 3.4.0 flexablelib tells **identifier columns** from **quantity and money columns**.

```python
t = Table(rows=[[1281, 15000, 25, 2026]], headers=['Folio', 'Total', 'Pieces', 'Year'], style_name='single')
t.int_format = ','
print(t)                 # default (as before 3.4): separators everywhere
t.id_columns = 'auto'    # Folio and Year are identifiers
print(t)
```

```text
┌───────┬────────┬────────┬───────┐
│ Folio │  Total │ Pieces │  Year │
├───────┼────────┼────────┼───────┤
│ 1,281 │ 15,000 │     25 │ 2,026 │
└───────┴────────┴────────┴───────┘
┌───────┬────────┬────────┬──────┐
│ Folio │  Total │ Pieces │ Year │
├───────┼────────┼────────┼──────┤
│  1281 │ 15,000 │     25 │ 2026 │
└───────┴────────┴────────┴──────┘
```

| `id_columns` | Meaning |
| --- | --- |
| `None` / `False` (default) | `int_format` applies to every integer column |
| `'auto'` / `True` | columns whose name says "identifier" (below) |
| `['Folio', 3]` | these columns, by header or position |

`id_names` replaces the words used by `'auto'`: `t.id_names = ['folio', 'order']`. `leading_zeros` and `custom_format` still apply to identifier columns, and `to_excel` writes them without a thousands format.

### How a name is recognised

`flexablelib.is_id_column(name, names=None, quantity_words=None)`: a column is an identifier when its whole name, or one of its words (split on spaces, `_`, `.`, `-` and camelCase), is in `flexablelib.ID_COLUMN_NAMES`, and none of its words is a quantity word. Accents and case are ignored.

```python
from flexablelib import is_id_column

for name in ['Folio', 'cliente_id', 'ClienteId', 'Código postal', 'SKU', 'Año', 'Total', 'Cantidad', 'Piezas']:
    print('{0:<14}'.format(name), is_id_column(name))
```

```text
Folio          True
cliente_id     True
ClienteId      True
Código postal  True
SKU            True
Año            True
Total          False
Cantidad       False
Piezas         False
```

In the interactive components, `DataTable` and `EditableTable` detect identifiers by default (`id_columns='auto'`), and a column may say `{'type': 'id'}` or `{'type': 'money'}` explicitly — see [Components](Components).
