# TUI and Widgets

`flexablelib-tui` (`pip install "flexablelib[tui]"`) turns the table library into a toolkit for **complete interactive terminal applications**: keyboard and mouse input on Linux, macOS and Windows, focus, key bindings, modal dialogs, notifications, timers, resize handling and in-place redraw that writes only the lines that changed. It is pure Python; `flexablelib[speed]` makes the per-line work run in C ([Performance and C Backend](Performance-and-C-Backend)).

The 80+ ready-made components live in `flexablelib-components` — see [Components](Components). The static widgets (`ProgressBar`, `Sparkline`, ...) are in [Layout and Grid](Layout-and-Grid).

Grids, cards, tables and widgets go inside an `App` unchanged.

## A first app

```python
from flexablelib import Card, Text, KeyHints
from flexablelib_tui import App

state = {'n': 0}

def add():
    state['n'] += 1
    app.notify('count is %d' % state['n'], 'success')

app = App(
    body=Card(title='Counter', body=Text('Press + to count, q to quit')),
    footer=KeyHints({'+': 'Add', 'q': 'Quit'}),
    bindings={'+': (add, 'Add one'), 'q': (lambda: app.exit(state['n']), 'Quit')},
)
```

`app.run()` starts the real interactive app on a terminal and returns what was passed to `app.exit(result)`. For tests, demos and documentation, `run` can be **headless**: no terminal, the keys fed one by one, the frame redrawn after each, the last frame returned.

```python
print(app.run(keys=['+', '+'], size=(44, 8)))
print(state)
```

```text
╭─ Counter ────────────────────────────────╮
│ Press + to count, q to qui+--------------+
│                           |✔ count is 1  |
│                           +--------------+
│                           +--------------+
│                           |✔ count is 2  |
╰───────────────────────────+--------------+
 +  Add   q  Quit                           
{'n': 2}
```

## `App`

```python
App(body=None, header=None, footer=None, bindings=None, interval=None, on_tick=None, mouse=False,
    stream=None, terminal=None, use_colors=None, keymap=None, screen_reader=None, announce=None,
    reduced_motion=None, ascii=None, focus_marker=None, min_size=None, title=None, lang=None, theme=None)
```

| Argument / method | Meaning |
| --- | --- |
| `body`, `header`, `footer` | any renderable or component; the body gets the lines between header and footer |
| `bindings` | `{key: callable}` or `{key: (callable, description)}`; descriptions feed the F1 help screen. Defaults: `ctrl+c` quits, `tab` / `shift+tab` move focus |
| `interval`, `on_tick(app)` | call `on_tick` that often (seconds) |
| `mouse` | `True` for clicks, drags and the wheel; `'hover'` also tracks the pointer |
| `keymap` | a `KeyMap` for remapping ([below](#keys-and-the-key-map)) |
| `screen_reader`, `announce`, `reduced_motion`, `ascii`, `focus_marker`, `min_size`, `title`, `lang`, `theme` | accessibility switches — see [Accessibility](Accessibility) |
| `app.run(keys=None, size=None, max_frames=None)` | run until `exit()`; with `keys` it is headless and returns the last frame |
| `app.exit(result=None)` | stop |
| `app.render(width, height)` | one frame as a string |
| `app.dispatch(key)` | route a key: the focused component, then its parents, then the bindings |
| `app.notify(message, kind='info', seconds=...)` | a toast in the top-right corner; kinds such as `'info'`, `'success'`, `'warning'`, `'error'` |
| `app.push(layer, position='center', modal=True)` / `app.pop()` | dialogs and floating layers; a modal layer takes every key and traps focus |
| `app.focus(component)`, `focus_next()`, `focus_previous()` | move the focus |

### Dialogs

```python
import flexablelib_components as C
from flexablelib import Text

def ask():
    app.push(C.ConfirmDialog(
        'Delete it?', title='Confirm', confirm_label='Yes', cancel_label='No',
        on_confirm=lambda: (app.pop(), app.notify('deleted')),
        on_cancel=app.pop))

app = App(body=Text('Press d to delete'), bindings={'d': (ask, 'Delete')})
print(app.run(keys=['d'], size=(44, 11)))
```

```text
Press d to delete                           
                                            
 ╭─ Confirm ──────────────────────────────╮ 
 │                                        │ 
 │ Delete it?                             │ 
 │                                        │ 
 │                        [>No<]  [ Yes ] │ 
 ╰─ esc ──────────────────────────────────╯ 
                                            
                                            
                                            
```

`Modal(content, title=None, buttons=(), width=60, closable=True, on_close=None)` wraps any component; `PromptDialog`, `LoadingOverlay` and `Popover` are in [Components](Components).

### Ticks

```python
ticks = {'n': 0}

def on_tick(a):
    ticks['n'] += 1
    if ticks['n'] == 3:
        a.exit('done')

clock = App(body=Text('working...'), interval=0.01, on_tick=on_tick)
```

`clock.run()` would loop on a real terminal until the third tick and return `'done'`.

## Your own component

Subclass `flexablelib_tui.Component`, return a list of lines from `draw(width, height)`, set `focusable = True`, handle keys in `on_key(key)` (return `True` when used) and list child components in `children()`.

```python
from flexablelib_tui import Component

class Counter(Component):
    focusable = True

    def __init__(self):
        super().__init__()
        self.n = 0

    def draw(self, width, height):
        marker = '>' if self.focused else ' '
        return ['%s Count: %d' % (marker, self.n)]

    def on_key(self, key):
        if key == '+':
            self.n += 1
            return True
        return False

demo = App(body=Card(title='Mine', body=Counter()))
print(demo.run(keys=['+', '+', '+'], size=(30, 5)))
```

```text
╭─ Mine ─────────────────────╮
│ > Count: 3                 │
│                            │
│                            │
╰────────────────────────────╯
```

For accessibility give your component a `role` and override `a11y_value()` / `a11y_state()` ([Accessibility](Accessibility)).

## Keys and the key map

A key is a `Key` (a `str` subclass) with **one name** whatever protocol the terminal speaks: `'a'`, `'enter'`, `'f5'`, `'ctrl+s'`, `'ctrl+alt+shift+f12'`. Modifiers always come in the order `ctrl+alt+shift+meta+super+hyper`; Shift folds into letters (`'ctrl+A'`), while Shift with a non-letter keeps the prefix (`'shift+tab'`). Named keys: `up down left right home end pageup pagedown insert delete backspace tab enter escape space f1`…`f24`. Special names: `paste` (bracketed paste, text in `key.char`), `focusin`/`focusout`, `mouse`, `scrollup`/`scrolldown`, `resize`.

```python
from flexablelib_tui import parse_keys, normalize_key, key_label

print(parse_keys('\x1b[A\x1bOP\x03a'))      # raw bytes -> Keys
print(normalize_key('Control+Shift+A'))
print(key_label('ctrl+s'), key_label('up', ascii=True))
```

```text
[Key('up'), Key('f1'), Key('ctrl+c'), Key('a')]
ctrl+A
Ctrl+S Arriba
```

`KeyParser` understands xterm/VT100/VT220, rxvt, the Linux console, Alt as ESC prefix, the **kitty keyboard protocol**, xterm `modifyOtherKeys`, bracketed paste, focus reporting and three mouse encodings, in one stream. On start-up `Terminal(keyboard='auto')` asks the terminal and picks the richest protocol; `keyboard='kitty' | 'modify' | 'legacy'` forces one. On Windows the console is read through the Win32 API.

A `KeyMap` renames incoming keys and names actions:

```python
from flexablelib_tui import KeyMap

keymap = KeyMap(remap={'j': 'down', 'k': 'up'})
print(keymap.describe('help'))              # how the help screen names the key
print(keymap.conflicts())                   # keys bound to two actions
app = App(body=Text('vim keys'), keymap=keymap)
```

```text
F1
{}
```

`keymap.save('keys.json')` / `KeyMap.load('keys.json')` persist it. The default actions are `focus_next`, `focus_prev`, `activate`, `cancel`, `quit`, `help` and `read_screen`. `python examples/keys.py` (from a checkout) is a live detector that prints every key, paste, focus change and mouse event.

## Mouse

`App(mouse=True)` turns on clicks, drags and the wheel. The app knows which component drew each cell of the last frame, so a press focuses what is under the pointer and clicks press buttons, toggle checkboxes, pick tabs, menu items and calendar days, sort table headers and more; the wheel scrolls what is under it; drags move `Split` dividers and scroll-bar thumbs; a modal dialog swallows clicks outside it. Components react through `on_mouse(event)` with a `MouseEvent(button, x, y, pressed)`.

## ScrollView

`ScrollView(content='', height=None, follow=False, scrollbar=True, step=3, follow_focus=True)` scrolls any content with the arrows, PgUp/PgDn, Home/End and the wheel. Since 3.7.0 it follows the focus: when a component inside it takes the focus (Tab reaches the ones out of view), its rows are brought into view.

```python
from flexablelib_tui import ScrollView

view = ScrollView(Text('\n'.join('line %d' % i for i in range(30))), height=5)
print(view.render(width=20))
```

```text
line 0             ┃
line 1             │
line 2             │
line 3             │
line 4             │
```

## Terminal and capabilities

```python
from flexablelib_tui import detect_capabilities

print(detect_capabilities())
```

```text
Capabilities(color='none', unicode=True, size=(80, 24), tty=False, term='xterm-256color', program='', dumb=False, windows=False, probed=False, ci=False)
```

`Capabilities` reports colour depth, Unicode, size, whether stdout is a TTY, the terminal name, and whether it is `dumb`, a Windows console or CI. `Terminal` is the object `App` uses to read keys and write frames; pass your own with `App(terminal=...)` for tests or unusual outputs.

## Environment variables

| Variable | Effect |
| --- | --- |
| `NO_COLOR`, `FORCE_COLOR=0..3` | colour off / forced level |
| `FLEXABLELIB_FRAMES=python` | pure-Python frame code even with C installed |
| `FLEXABLELIB_SCREEN_READER`, `FLEXABLELIB_REDUCED_MOTION`, `FLEXABLELIB_ASCII`, `FLEXABLELIB_FOCUS_MARKER`, `FLEXABLELIB_A11Y`, `FLEXABLELIB_THEME`, `FLEXABLELIB_LANG` | accessibility defaults ([Accessibility](Accessibility)) |
| `FLEXABLELIB_IMAGE`, `FLEXABLELIB_IMAGES`, `FLEXABLELIB_NO_BROWSER`, `FLEXABLELIB_NO_PILLOW` | pictures ([Images](Images)) |

## Examples in the repository

- [`examples/admin.py`](https://github.com/Opus-Perpetuus/flexablelib/blob/main/examples/admin.py): a complete back-office app (`AppShell`, `Stat` cards, `LineChart`, `Timeline`, `DataTable` + `FilterBar`, forms, command palette on Ctrl-K). `python examples/admin.py --frame 120x36 --keys "tab,down,enter"` prints one frame instead of starting the UI.
- [`examples/dashboard.py`](https://github.com/Opus-Perpetuus/flexablelib/blob/main/examples/dashboard.py): grid dashboard with `Live` (`--live 10`).
- [`examples/keys.py`](https://github.com/Opus-Perpetuus/flexablelib/blob/main/examples/keys.py): live key detector.
