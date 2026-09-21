# Installation

LaTeXtify is a Python package on [PyPI](https://pypi.org/project/latextify/).

## Requirements

- **Python 3.10+**
- **No TeX distribution needed.** LaTeXtify downloads and manages the
  [Tectonic](https://tectonic-typesetting.github.io/) engine automatically the
  first time you use `--pdf`, and pandoc ships bundled in the wheel.

## Install with pip

```bash
pip install latextify
```

That is the whole install — the `latextify` command lands on your PATH. It also
works with `uv pip install latextify` or `pipx install latextify`.

## Optional extras

LaTeXtify keeps the base install light. Add extras as needed:

```bash
pip install "latextify[gui]"      # the drag-and-drop Web GUI (latextify gui)
pip install "latextify[cairo]"    # higher-fidelity SVG->PDF via cairosvg
pip install "latextify[legacy]"   # inspect metadata in old .doc/.ppt/.xls files
```

- **`gui`** — pulls in FastAPI + Uvicorn so `latextify gui` works. Without it,
  the CLI still fully works; only the browser front end is unavailable.
- **`cairo`** — the preferred SVG-to-PDF converter. It ships native cairo
  bindings that often fail to load on Windows (missing GTK runtime DLLs), so
  it is optional: LaTeXtify automatically falls back to a pure-Python
  `svglib`+`reportlab` path when cairo is unavailable. You only need this extra
  if you have SVG figures and want the highest fidelity.
- **`legacy`** — enables read-only metadata inspection of pre-2007 OLE Office
  files (`.doc`, `.ppt`, `.xls`). Those formats cannot be safely cleaned;
  save them in a modern Office format first.

## Install from source (development)

Clone and use [uv](https://docs.astral.sh/uv/) (the project's package manager):

```bash
git clone https://github.com/pquarterman17/LaTeXtify
cd LaTeXtify
uv sync                 # add --extra gui / --extra cairo for the extras
```

`uv sync` creates a virtual environment and installs the dependencies. From a
source checkout, run commands with `uv run latextify ...` (uv activates the
environment for you) — everywhere else in this wiki the examples assume a
pip install, so they use a bare `latextify ...`.

## First `--pdf` run

The first time you compile a PDF, a pinned Tectonic release is fetched,
SHA-256 verified, and cached. Tectonic may also download LaTeX support packages
on demand; a previously cached workload can then compile offline, while a new
journal/package may need the network again. See [[Troubleshooting]] if the
download fails behind a proxy or on an air-gapped machine.

## Air-gapped / offline machines

For a Windows machine with no internet, download one of these release assets
on a connected computer and transfer it as a ZIP:

- **`LaTeXtify-Windows-Portable.zip`** — recommended for normal use. Extract
  it and run `LaTeXtify.exe`; Python, Pandoc, Tectonic, the warmed TeX cache,
  GUI, and a synthetic combined Word/EMF test document are included.
- **`LaTeXtify-Windows-Offline-Repo.zip`** — the full editable repository,
  including a portable Python runtime, offline dependencies, tests, and the
  same browser GUI. Extract it and run `startup.bat`.

Neither Windows package uses `uv`, pip, GitHub, or another network service on
the target machine. Run `Verify-LaTeXtify.bat` after extraction if endpoint
security may have quarantined a file. It checks the package's internal file
manifest; verify the ZIP itself against `SHA256SUMS.txt` from the release before
transferring it when download authenticity matters.

To build a conventional self-contained install kit yourself on a connected
machine:

```bash
latextify make-kit --target win-x64 --zip
```

This bundles the wheels, the Tectonic binary, and a pre-warmed TeX package
cache so `--pdf` compiles work fully offline. Use `--with-gui` to include the
GUI dependencies and `--no-warm-tex` for a smaller emit-only kit. The kit ships
its own `install.py` and a `README-OFFLINE.md` — including what to do if a
locked-down machine blocks the bundled pandoc/Tectonic binaries.

## Verifying the install

```bash
latextify journals          # should list the registered journal templates
latextify --help            # top-level command overview
```

In the GUI, use **System check** to exercise Pandoc, Tectonic, the TeX cache,
PDF compilation, writable storage, and EMF/WMF conversion. Its downloadable
report contains runtime status, not manuscript content.
