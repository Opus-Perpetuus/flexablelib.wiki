# Accessibility

`flexablelib-tui` and `flexablelib-components` aim to be usable with **only a keyboard, without colour, without Unicode, with motion turned down and with a screen reader**. This page lists what the library does, the switches, and the automatic checks that keep it that way.

```python
import flexablelib_components as C
from flexablelib import Text
from flexablelib_tui import App, accessibility
```

## Settings

All switches live in `flexablelib_tui.accessibility.settings`. They are read from the environment, and an `App` argument overrides each one for that app:

| `App(...)` argument | Environment | Effect |
| --- | --- | --- |
| `screen_reader=True` | `FLEXABLELIB_SCREEN_READER=1` | linear text instead of a drawn screen, change announcements |
| `announce='stdout'` | | where announcements go: `'stdout'`, `'stderr'`, a path, a stream or a callable |
| `reduced_motion=True` | `FLEXABLELIB_REDUCED_MOTION=1` | spinners and skeletons stand still |
| `ascii=True` | `FLEXABLELIB_ASCII=1` | ASCII borders, symbols and key names |
| `focus_marker=True` | `FLEXABLELIB_FOCUS_MARKER=1` | focus and selection shown with text markers in colour too |
| `theme='high-contrast'` | `FLEXABLELIB_THEME=high-contrast` | theme for every component that did not choose one |
| `lang='en'` | `FLEXABLELIB_LANG=en` | language of roles and states (`es` by default) |
| `min_size=(60, 16)` | | a message instead of a squeezed screen |
| `title='Customers'` | | the application name read first |

`FLEXABLELIB_A11Y=1` turns on `focus_marker` and `reduced_motion` together. `accessibility.configure(...)` changes the process-wide settings and works as a context manager:

```python
print(accessibility.settings)
with accessibility.configure(ascii=True):
    print(C.Alert('Saved', 'success').render(width=24))
```

```text
Settings(screen_reader=False, reduced_motion=False, ascii=False, focus_marker=False, lang='es', theme=None)
+----------------------+
| + Saved              |
+----------------------+
```

### Colour environment

- `NO_COLOR` (any non-empty value) turns colour off and wins over everything else; an empty `NO_COLOR=` is ignored, as no-color.org says.
- `FORCE_COLOR=0|1|2|3` forces none, 16, 256 or true colour, even into a pipe. Hex colours and grey levels follow it.
- `TERM=dumb` turns colour off and, for a real terminal, switches the app to screen-reader (linear) mode, since there is no cursor addressing.

Without colour the layout is the same and no escape sequence is written; focus and selection move to text markers.

## Keyboard

Everything works with the keyboard alone:

- Tab / Shift+Tab move the focus in screen order; `tab_index` changes the order (`-1` leaves a component out of Tab while clicks still focus it);
- modal dialogs trap the focus and give it back when they close;
- F1 opens a help screen built from the key bindings and their descriptions (`App(bindings={'ctrl+s': (save, 'Save')})`);
- in screen-reader mode Ctrl+R reads the whole screen again;
- every action can be remapped with a `KeyMap` ([TUI and Widgets](TUI-and-Widgets#keys-and-the-key-map)).

## Focus visible without colour

Focus never depends on colour alone. Without colour (or with `focus_marker=True`) the focused component shows a text marker: `>` before inputs, buttons as `[>Save<]`, tabs as `[>Clients<]`, menus and lists with `>` on the current item, pagination as `>3<`, a heavy frame on the selected catalogue card.

```python
form = C.Form([C.TextInput('Name', required=True), C.Button('Help')],
              submit_label='Save', cancel_label='Cancel')
print(App(body=form).run(keys=['tab'], size=(44, 7)))
```

```text
Name*                                       
  ________________________                  
                                            
[>Help<]                                    
                                            
                        [ Cancel ]  [ Save ]
                                            
```

## Themes

`Theme.preset(name)` or `App(theme=name)`:

| Theme | For |
| --- | --- |
| `default` | everyday use (message colours reach WCAG AA, 4.5:1, on black) |
| `high-contrast` | white on black, strong accents |
| `high-contrast-light` | the same on white |
| `deuteranopia`, `protanopia` | red/green colour blindness: sky blue and amber (Okabe–Ito) instead of green and orange |
| `tritanopia` | blue/yellow colour blindness: cyan, yellow and red, violet instead of blue |
| `monochrome` | bold, underline and reverse only |

The tests compute the WCAG contrast ratio of every foreground/background pair of each theme and simulate the three colour-vision deficiencies (Machado et al. 2009) to check that success, warning and error colours stay apart.

```python
from flexablelib_components import Theme

print(accessibility.contrast_ratio('#ffffff', '#000000'))
for role, ratio in list(Theme.preset('high-contrast').contrast().items())[:3]:
    print(role, ratio)
```

```text
21.0
accent 19.56
muted 13.62
text 21.0
```

## Status: symbol and word, never colour alone

Badges, alerts, notifications, timelines and validation messages carry a symbol and a word as well as a colour: `✔ Success`, `⚠ Warning`, `✖ Error`, `ℹ Info` (`+ ! x i` in ASCII mode). Chart series use different markers. `status_symbol(kind, word=True)` gives them to your own components.

```python
print(accessibility.status_symbol('success', word=True, lang='en'))
print(accessibility.status_symbol('error', ascii=True, word=True, lang='en'))
```

```text
✔ Success
x Error
```

## Screen readers

With `screen_reader=True` the app writes **linear text**, one line per component, instead of drawing a screen: label, role, value, state and description, the focused one marked `>`. Changes are **announced**: focus moves, new values, opened dialogs, notifications, errors. Announcements are de-duplicated and go to `announce=` (a speech synthesiser can read a file or a callback).

```python
app = App(body=C.Form([C.TextInput('Name', required=True), C.Checkbox('Subscribe')],
                      submit_label='Save', cancel_label='Cancel'),
          screen_reader=True, lang='en', title='Customers')
print(app.run(keys=['tab'], size=(44, 10)))
```

```text
Customers
  form
  Name, edit text, required, empty
> Subscribe, checkbox, not checked
  Cancel, button
  Save, button
```

Every component has a `role` (`button`, `checkbox`, `combobox`, `grid`, `tablist`, `dialog`, `alert` ...), an accessible name (`a11y_label`, or its label, title, placeholder or name), a value (`a11y_value()`) and states (`a11y_state()`: checked, expanded, selected, required, invalid, busy, disabled). `describe(component.a11y())` builds the sentence. Your own components set `role` and override those methods.

## Reduced motion and ASCII

- `reduced_motion`: spinners show one still frame plus their text, skeletons do not shimmer, nothing moves on a timer.
- `ascii`: borders become `+-|`, symbols and arrows ASCII stand-ins, key names words. It is applied to the finished frame by `ascii_fold` (C-accelerated, with a Python fallback that gives the same result), and turns on by itself when the terminal cannot show Unicode.

## Pictures

An `Image` always has a text alternative (`alt`); see [Images](Images#accessibility).

## Small terminals

Layouts reflow (the sidebar hides, cards wrap, tables squeeze columns). Below `min_size` the app shows a "window too small" message instead of an unreadable screen.

## Automatic audit

```python
form = C.Form([C.TextInput('Name', required=True), C.Button('Go')])
for issue in accessibility.audit([form]):
    print(issue)              # AuditIssue(component, check, message)

form = C.Form([C.TextInput('Name', required=True), C.Button('Go')], a11y_label='Contact form')
print(accessibility.audit([form]))
```

```text
AuditIssue(Form, 'label', 'no label')
[]
```

`audit` renders each component focused and unfocused, with and without colour, and reports a missing role, a missing label, and focus that is not visible (the plain text and the bold/reverse/underline attributes must change, not only the colours). Give an unlabeled component `a11y_label='...'` to fix a `no label` report. The repository's test suite audits **every** component under every theme and checks theme contrast, so a new component cannot ship without them.

## Tables and cards

`Table`, `Card` and `Grid` output is plain text: it works with `NO_COLOR`, never needs colour to carry meaning unless you choose so, and pairs well with screen readers when you use a simple style (`markdown`, `psql`, `ascii_rows`) and a title or caption that states what the table is.
