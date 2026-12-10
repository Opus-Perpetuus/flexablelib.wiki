# Unicode and Widths

`len()` is the wrong answer to "how many terminal columns does this text take?" — twice:

1. **ANSI escape sequences take zero columns.** `len('\x1b[31mab\x1b[0m')` is 11, but the terminal shows two characters.
2. **Not every character is one column wide.** CJK ideographs, Hangul and most emoji take two; combining marks, zero-width joiners and variation selectors take none.

flexablelib measures everything in terminal columns. `flexablelib/text_width.py` is the single source of truth; `Table`, `Card`, `Grid`, the widgets and the components never call `len()` on user data.

```python
from flexablelib.fast import visible_width, strip_ansi, implementation

print(visible_width('hello'))              # 5
print(visible_width('日本語'))              # 6 (three wide characters)
print(visible_width('\x1b[31mred\x1b[0m')) # 3 (escape codes are free)
print(visible_width('e\u0301'))            # 1 (e + combining acute)
print(visible_width('👨‍👩‍👧'))                 # 6: a ZWJ family, measured per codepoint
print(repr(strip_ansi('\x1b[1mbold\x1b[0m')))
print(implementation())
```

```text
5
6
3
1
6
'bold'
C extension
```

`implementation()` is `'C extension'` when the compiled measuring code is loaded and `'pure Python'` otherwise; both give identical results.

## Tables with wide text

```python
from flexablelib import Table

t = Table(rows=[['日本語', '東京'], ['Ana', 'CDMX'], ['e\u0301clair', 'ok']],
          headers=['名前', 'City'], style_name='rounded')
print(t)
```

```text
╭────────┬──────╮
│ 名前   │ City │
├────────┼──────┤
│ 日本語 │ 東京 │
│ Ana    │ CDMX │
│ éclair │ ok   │
╰────────┴──────╯
```

Padding, truncation (`overflow='ellipsis'`) and wrapping all work on columns, never splitting a wide character: a character that does not fit is replaced by padding.

```python
t = Table(rows=[['日本語のテキストはとても長いです']], headers=['text'], style_name='single')
t.max_width = 16
t.overflow = 'ellipsis'
print(t)
```

```text
┌─────────────┐
│ text        │
├─────────────┤
│ 日本語の... │
└─────────────┘
```

## The helpers

Everything in `flexablelib.text_width` is public:

| Function | What it does |
| --- | --- |
| `visible_width(text)` | columns the text occupies (ANSI-aware) |
| `char_width(ch)` | columns of one character |
| `strip_ansi(text)`, `has_ansi(text)` | remove or detect escape sequences |
| `pad_to_width(text, width, align)` | pad to an exact width |
| `truncate_to_width(text, width, ...)` | cut to a width |
| `wrap_to_width(text, width)` | wrap at spaces to a width |
| `slice_by_width`, `partition_by_width`, `splice_by_width`, `strip_by_width` | column-based slicing |
| `expand_tabs(text, size)` | tabs to spaces on a tab-stop grid |
| `tokenize`, `measured_clusters` | split into escape sequences and visible clusters |
| `sgr_is_open(text)` | does the text leave a colour switched on? |

```python
from flexablelib.text_width import truncate_to_width, wrap_to_width, pad_to_width

print(repr(truncate_to_width('日本語です', 7)))
print(wrap_to_width('wide 日本語 words wrap on columns', 12))
print(repr(pad_to_width('日本', 8, 'r')))
```

```text
'日本...'
['wide 日本語', 'words wrap', 'on columns']
'    日本'
```

## Hyperlinks and other escapes

OSC 8 hyperlinks (`ESC ] 8 ; ; url ST`), colour sequences and two-byte escapes are zero-width. A link inside a table cell keeps its alignment.

## Known limits

- A terminal and a library may disagree about a character's width. flexablelib's compiled code uses Unicode 16 tables; the pure-Python path uses the `unicodedata` of your interpreter, so very new characters (about 190 added in recent Unicode versions) can differ between the two on older Pythons. If a particular emoji looks misaligned, check what your *terminal* thinks: the library cannot ask it.
- Some terminals draw emoji with variation selectors or flags at a different width than they report. Prefer tests on the terminals you target ([FAQ and Troubleshooting](FAQ-and-Troubleshooting)).
- Windows legacy code pages cannot show box drawing; use an ASCII style or `chcp 65001`.
