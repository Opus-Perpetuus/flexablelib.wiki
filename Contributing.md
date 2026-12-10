# Contributing

Thanks for helping! Bug reports, docs fixes, new styles and features are all welcome. The canonical guide is [CONTRIBUTING.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CONTRIBUTING.md); this page adds the practical details. Everyone taking part is expected to follow the [Code of Conduct](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CODE_OF_CONDUCT.md).

## Ways to help

| You want to | Do this |
| --- | --- |
| report a bug | [open a bug report](https://github.com/Opus-Perpetuus/flexablelib/issues/new?template=bug_report.yml) with the smallest script that reproduces it |
| ask for a feature | [open a feature request](https://github.com/Opus-Perpetuus/flexablelib/issues/new?template=feature_request.yml): describe the use case, not only the API |
| ask how to do something | [Discussions](https://github.com/Opus-Perpetuus/flexablelib/discussions) or a question issue; check [FAQ and Troubleshooting](FAQ-and-Troubleshooting) first |
| fix docs or improve this wiki | send a pull request for files in the repository; for the wiki, open an issue or Discussion with the correction |
| report a security problem | **privately**, via [security advisories](https://github.com/Opus-Perpetuus/flexablelib/security/advisories/new) ([SECURITY.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/SECURITY.md)) |

## Set up

```bash
git clone https://github.com/Opus-Perpetuus/flexablelib
cd flexablelib
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e .                                  # also builds the optional C extension
pip install -r requirements-dev.txt
python -m pytest                                  # run from the repository root
```

The package has **no runtime dependencies** and that is a feature: code that needs a third-party library goes behind an extra in `setup.py` (`extras_require`) and an import inside the function that uses it.

Run from the repository root: the package is imported straight from the source tree, and the `style_name` setter reads `style_examples.md` relative to the working directory.

### Test modes CI runs

| Mode | How |
| --- | --- |
| Python 3.8 – 3.14, pure-Python fallback | `python -m pytest` |
| no optional packages (a bare `pip install flexablelib`) | `FLEXABLELIB_CORE_ONLY=1 python -m pytest` |
| Python frame code even with C installed | `FLEXABLELIB_FRAMES=python python -m pytest` |
| C extensions live | `pip install -e . && (cd packages/speedups && python setup.py build_ext --inplace)` then `python -m pytest` |

The C and pure-Python measurement paths must agree **exactly** (`flexablelib/fast.py`, `text_width.py`, `flexablelib/_frames.py`).

## Layout of the repository

| Path | What |
| --- | --- |
| `flexablelib/` | the core: `table.py`, `layout.py`, `columns.py`, `cells.py`, `style_compositions.py`, `text_width.py`, `colors.py`, readers/writers |
| `packages/tui/`, `packages/components/`, `packages/speedups/` | the three optional distributions |
| `tests/` | pytest suite; golden-output tests compare the rendered string |
| `docs/`, `ARCHITECTURE.md`, `style_examples.md` | guides, the design notes, all 54 styles |
| `tools/` | benchmarks and generators |
| `examples/` | `dashboard.py`, `admin.py`, `keys.py` |

[ARCHITECTURE.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/ARCHITECTURE.md) explains the rendering pipeline, how styles are defined, merges, column widths and wrapping.

## Pull requests

1. Fork, create a branch, and open the pull request against `main`. Keep it focused on **one change**.
2. Add a test in `tests/` that fails without your change. Golden-output tests (compare the rendered string) are the norm here.
3. `python -m pytest` must pass; CI runs it on Python 3.8 – 3.14, with no extras, and with the C extensions on Linux, Windows and macOS.
4. Public behaviour changes go into `CHANGELOG.md` under an *Unreleased* heading. Don't bump the version; maintainers do that at release time.
5. Use conventional commit messages (`fix: …`, `feat: …`, `docs: …`).
6. Fill in the pull request template: what and why, the checklist, and any follow-ups.

A maintainer reviews every pull request; CI must be green before it is merged. Small PRs are reviewed faster.

### What makes a good bug report

A short script, the table you got (paste it), the table you expected, and the environment:

```python
import sys
from importlib.metadata import version
from flexablelib.fast import implementation

print(version('flexablelib'), sys.version.split()[0], implementation())
```

```text
3.7.18 3.13.5 C extension
```

Add your OS and terminal (and font, for alignment problems).

## Adding a border style

Styles are data in `flexablelib/style_compositions.py`. See [ARCHITECTURE.md](https://github.com/Opus-Perpetuus/flexablelib/blob/main/ARCHITECTURE.md) for the field meanings, then regenerate `style_examples.md` (`python tools/style_examples.py`) and add the name to the style tests.

## Regenerating README images

```bash
pip install pillow
python tools/readme_gallery.py     # writes docs/img/*.png from the current code
```

## Code style

- Python 3.8-compatible syntax; type hints where they help; `py.typed` is shipped.
- Measure text only with the helpers in `flexablelib/text_width.py` (never `len()` on user text).
- Keep the public API stable: within a major version, public `Table` attributes and methods are not removed or renamed without a deprecation warning in at least one prior release.
- No runtime dependencies in the core.

## Versioning and releases

flexablelib follows [semantic versioning](https://semver.org). The version number is shared by `flexablelib`, `flexablelib-tui`, `flexablelib-components` and `flexablelib-speedups`; releases are listed in the [CHANGELOG](https://github.com/Opus-Perpetuus/flexablelib/blob/main/CHANGELOG.md) and summarised in [Changelog and Versions](Changelog-and-Versions).

## License

By contributing you agree that your contributions are licensed under the [MIT License](https://github.com/Opus-Perpetuus/flexablelib/blob/main/LICENSE).
