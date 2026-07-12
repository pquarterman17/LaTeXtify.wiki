# Installation

LaTeXtify is a Python package. It is **not yet on PyPI**, so install from
source with [uv](https://docs.astral.sh/uv/) (the project's package manager).

## Requirements

- **Python 3.11+**
- **uv** — [install instructions](https://docs.astral.sh/uv/getting-started/installation/)
- **No TeX distribution needed.** LaTeXtify downloads and manages the
  [Tectonic](https://tectonic-typesetting.github.io/) engine automatically the
  first time you use `--pdf`.

## Install from source

```bash
git clone https://github.com/pquarterman17/LaTeXtify
cd LaTeXtify
uv sync
```

`uv sync` creates a virtual environment and installs the dependencies. Run
commands with `uv run latextify ...` (uv activates the environment for you).

## Optional extras

LaTeXtify keeps the base install light. Add extras as needed:

```bash
uv sync --extra gui      # the drag-and-drop Web GUI (latextify gui)
uv sync --extra cairo    # higher-fidelity SVG->PDF via cairosvg
```

- **`gui`** — pulls in FastAPI + Uvicorn so `latextify gui` works. Without it,
  the CLI still fully works; only the browser front end is unavailable.
- **`cairo`** — the preferred SVG-to-PDF converter. It ships native cairo
  bindings that often fail to load on Windows (missing GTK runtime DLLs), so
  it is optional: LaTeXtify automatically falls back to a pure-Python
  `svglib`+`reportlab` path when cairo is unavailable. You only need this extra
  if you have SVG figures and want the highest fidelity.

## First `--pdf` run

The first time you compile a PDF, Tectonic is fetched and cached (and it may
download LaTeX support packages on demand). This needs network access once;
subsequent compiles are offline. See [[Troubleshooting]] if the download
fails behind a proxy or on an air-gapped machine.

## Air-gapped / offline machines

For a machine with no internet, build a self-contained install kit on a
connected machine and copy it over:

```bash
uv run latextify make-kit --target win-x64 --zip
```

This bundles the wheels, the Tectonic binary, and a pre-warmed TeX package
cache so `--pdf` compiles work fully offline. Use `--with-gui` to include the
GUI dependencies and `--no-warm-tex` for a smaller emit-only kit.

## Verifying the install

```bash
uv run latextify journals          # should list 14 journal templates
uv run latextify --help            # top-level command overview
```
