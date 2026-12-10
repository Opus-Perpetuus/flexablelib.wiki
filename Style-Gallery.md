# Style Gallery

All **54** border styles of flexablelib 3.7.18, each rendering the same small table (`Table(rows=..., headers=..., style_name=NAME)`). See [Styles and Themes](Styles-and-Themes) for how to choose and customise one.

### `borderless_compact_header_gap`

```text
Name Age Balance
                
Ana   28 1234.5 
Luis  31   99.25
```

### `borderless_compact`

```text
Name Age Balance
Ana   28 1234.5 
Luis  31   99.25
```

### `borderless`

```text
 Name   Age   Balance 
 Ana     28   1234.5  
 Luis    31     99.25 
```

### `single`

```text
┌──────┬─────┬─────────┐
│ Name │ Age │ Balance │
├──────┼─────┼─────────┤
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `single_rows`

```text
┌──────┬─────┬─────────┐
│ Name │ Age │ Balance │
├──────┼─────┼─────────┤
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `single_double_underline_rows`

```text
┌──────┬─────┬─────────┐
│ Name │ Age │ Balance │
╞══════╪═════╪═════════╡
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `single_double_underline_rows_open_header`

```text
┌──────────────────────┐
│ Name   Age   Balance │
╞══════╤═════╤═════════╡
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `single_double_underline_open_body`

```text
┌──────┬─────┬─────────┐
│ Name │ Age │ Balance │
╞══════╧═════╧═════════╡
│ Ana     28   1234.5  │
│ Luis    31     99.25 │
└──────────────────────┘
```

### `single_double_underline_open`

```text
┌──────────────────────┐
│ Name   Age   Balance │
╞══════════════════════╡
│ Ana     28   1234.5  │
│ Luis    31     99.25 │
└──────────────────────┘
```

### `rounded`

```text
╭──────┬─────┬─────────╮
│ Name │ Age │ Balance │
├──────┼─────┼─────────┤
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
╰──────┴─────┴─────────╯
```

### `rounded_rows`

```text
╭──────┬─────┬─────────╮
│ Name │ Age │ Balance │
├──────┼─────┼─────────┤
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
╰──────┴─────┴─────────╯
```

### `rounded_double_underline`

```text
╭──────┬─────┬─────────╮
│ Name │ Age │ Balance │
╞══════╪═════╪═════════╡
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
╰──────┴─────┴─────────╯
```

### `rounded_double_underline_open_header`

```text
╭──────────────────────╮
│ Name   Age   Balance │
╞══════╤═════╤═════════╡
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
╰──────┴─────┴─────────╯
```

### `rounded_double_underline_open`

```text
╭──────────────────────╮
│ Name   Age   Balance │
╞══════════════════════╡
│ Ana     28   1234.5  │
│ Luis    31     99.25 │
╰──────────────────────╯
```

### `double_rows`

```text
╔══════╦═════╦═════════╗
║ Name ║ Age ║ Balance ║
╠══════╬═════╬═════════╣
║ Ana  ║  28 ║ 1234.5  ║
╠══════╬═════╬═════════╣
║ Luis ║  31 ║   99.25 ║
╚══════╩═════╩═════════╝
```

### `double_frame_rows`

```text
╔══════╤═════╤═════════╗
║ Name │ Age │ Balance ║
╠══════╪═════╪═════════╣
║ Ana  │  28 │ 1234.5  ║
╟──────┼─────┼─────────╢
║ Luis │  31 │   99.25 ║
╚══════╧═════╧═════════╝
```

### `double_frame_rows_open_header`

```text
╔══════════════════════╗
║ Name   Age   Balance ║
╠══════╤═════╤═════════╣
║ Ana  │  28 │ 1234.5  ║
╟──────┼─────┼─────────╢
║ Luis │  31 │   99.25 ║
╚══════╧═════╧═════════╝
```

### `double_frame_open_body`

```text
╔══════╤═════╤═════════╗
║ Name │ Age │ Balance ║
╠══════╧═════╧═════════╣
║ Ana     28   1234.5  ║
║ Luis    31     99.25 ║
╚══════════════════════╝
```

### `double_frame_open`

```text
╔══════════════════════╗
║ Name   Age   Balance ║
╠══════════════════════╣
║ Ana     28   1234.5  ║
║ Luis    31     99.25 ║
╚══════════════════════╝
```

### `double_horizontal`

```text
╒══════╤═════╤═════════╕
│ Name │ Age │ Balance │
╞══════╪═════╪═════════╡
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
╘══════╧═════╧═════════╛
```

### `double_horizontal_rows`

```text
╒══════╤═════╤═════════╕
│ Name │ Age │ Balance │
╞══════╪═════╪═════════╡
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
╘══════╧═════╧═════════╛
```

### `double_header`

```text
╔══════╦═════╦═════════╗
║ Name ║ Age ║ Balance ║
╚══════╩═════╩═════════╝
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `double_header_rows`

```text
╔══════╦═════╦═════════╗
║ Name ║ Age ║ Balance ║
╚══════╩═════╩═════════╝
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `double_header_open_header`

```text
╔══════════════════════╗
║ Name   Age   Balance ║
╚══════════════════════╝
│ Ana  │  28 │ 1234.5  │
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `double_header_rows_open_header`

```text
╔══════════════════════╗
║ Name   Age   Balance ║
╚══════════════════════╝
│ Ana  │  28 │ 1234.5  │
├──────┼─────┼─────────┤
│ Luis │  31 │   99.25 │
└──────┴─────┴─────────┘
```

### `double_header_open`

```text
╔══════════════════════╗
║ Name   Age   Balance ║
╚══════════════════════╝
│ Ana     28   1234.5  │
│ Luis    31     99.25 │
└──────────────────────┘
```

### `dashed`

```text
┌┄┄┄┄┄┄┬┄┄┄┄┄┬┄┄┄┄┄┄┄┄┄┐
┊ Name ┊ Age ┊ Balance ┊
┝╍╍╍╍╍╍┿╍╍╍╍╍┿╍╍╍╍╍╍╍╍╍┥
┊ Ana  ┊  28 ┊ 1234.5  ┊
┊ Luis ┊  31 ┊   99.25 ┊
└┄┄┄┄┄┄┴┄┄┄┄┄┴┄┄┄┄┄┄┄┄┄┘
```

### `dotted_rows`

```text
........................
: Name : Age : Balance :
:......:.....:.........:
: Ana  :  28 : 1234.5  :
:......:.....:.........:
: Luis :  31 :   99.25 :
:......:.....:.........:
```

### `ascii_rows`

```text
+------+-----+---------+
| Name | Age | Balance |
+------+-----+---------+
| Ana  |  28 | 1234.5  |
+------+-----+---------+
| Luis |  31 |   99.25 |
+------+-----+---------+
```

### `ascii_rounded`

```text
.----------------------.
| Name | Age | Balance |
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
'----------------------'
```

### `ascii_double_underline_rows`

```text
+------+-----+---------+
| Name | Age | Balance |
+======+=====+=========+
| Ana  |  28 | 1234.5  |
+------+-----+---------+
| Luis |  31 |   99.25 |
+------+-----+---------+
```

### `ascii_double_underline_open_header`

```text
+----------------------+
| Name   Age   Balance |
+======+=====+=========+
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
+------+-----+---------+
```

### `ascii_double_underline_open_body`

```text
+------+-----+---------+
| Name | Age | Balance |
+======+=====+=========+
| Ana     28   1234.5  |
| Luis    31     99.25 |
+----------------------+
```

### `ascii_double_underline_open`

```text
+----------------------+
| Name   Age   Balance |
+======================+
| Ana     28   1234.5  |
| Luis    31     99.25 |
+----------------------+
```

### `ascii_align_markers`

```text
+ ~<~  + ~>~ +     ~>~ +
| Name | Age | Balance |
+ ~<~  + ~>~ +     ~>~ +
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
+ ~<~  + ~>~ +     ~>~ +
```

### `tilde`

```text
+------+-----+---------+
| Name | Age | Balance |
O~~~~~~O~~~~~O~~~~~~~~~O
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
O~~~~~~O~~~~~O~~~~~~~~~O
```

### `tilde_rows`

```text
+------+-----+---------+
| Name | Age | Balance |
O~~~~~~O~~~~~O~~~~~~~~~O
| Ana  |  28 | 1234.5  |
+------+-----+---------+
| Luis |  31 |   99.25 |
O~~~~~~O~~~~~O~~~~~~~~~O
```

### `tilde_rows_open_header`

```text
+----------------------+
| Name   Age   Balance |
O~~~~~~O~~~~~O~~~~~~~~~O
| Ana  |  28 | 1234.5  |
+------+-----+---------+
| Luis |  31 |   99.25 |
O~~~~~~O~~~~~O~~~~~~~~~O
```

### `tilde_open`

```text
+----------------------+
| Name   Age   Balance |
O~~~~~~~~~~~~~~~~~~~~~~O
| Ana     28   1234.5  |
| Luis    31     99.25 |
O~~~~~~~~~~~~~~~~~~~~~~O
```

### `lines_ascii`

```text
----------------------
 Name   Age   Balance 
----------------------
 Ana     28   1234.5  
 Luis    31     99.25 
----------------------
```

### `lines_ascii_double`

```text
======================
 Name   Age   Balance 
======================
 Ana     28   1234.5  
 Luis    31     99.25 
======================
```

### `lines_ascii_header_only`

```text
 Name   Age   Balance 
----------------------
 Ana     28   1234.5  
 Luis    31     99.25 
```

### `lines_ascii_double_header_only`

```text
 Name   Age   Balance 
======================
 Ana     28   1234.5  
 Luis    31     99.25 
```

### `lines_single`

```text
──────────────────────
 Name   Age   Balance 
──────────────────────
 Ana     28   1234.5  
 Luis    31     99.25 
──────────────────────
```

### `lines_double`

```text
══════════════════════
 Name   Age   Balance 
══════════════════════
 Ana     28   1234.5  
 Luis    31     99.25 
══════════════════════
```

### `lines_single_header_only`

```text
 Name   Age   Balance 
──────────────────────
 Ana     28   1234.5  
 Luis    31     99.25 
```

### `lines_double_header_only`

```text
 Name   Age   Balance 
══════════════════════
 Ana     28   1234.5  
 Luis    31     99.25 
```

### `underlined_ascii`

```text
Name Age Balance
---- --- -------
Ana   28 1234.5 
Luis  31   99.25
```

### `underlined_single`

```text
Name Age Balance
──── ─── ───────
Ana   28 1234.5 
Luis  31   99.25
──── ─── ───────
```

### `markdown`

```text
| Name | Age | Balance |
|------|-----|---------|
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
```

### `markdown_aligned`

```text
| Name | Age | Balance |
| :--- | --: | ------: |
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
```

### `org`

```text
| Name | Age | Balance |
|------+-----+---------|
| Ana  |  28 | 1234.5  |
| Luis |  31 |   99.25 |
```

### `psql`

```text
 Name | Age | Balance 
------+-----+---------
 Ana  |  28 | 1234.5  
 Luis |  31 |   99.25 
```

### `rst`

```text
====== ===== =========
 Name   Age   Balance 
====== ===== =========
 Ana     28   1234.5  
 Luis    31     99.25 
====== ===== =========
```
