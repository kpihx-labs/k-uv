# Libraries Without Entrypoints (no CLI)

Moved out of `SKILL.md` on 2026-10-03 (334 lines, over the 300-line cap). The
operative rule stays in `SKILL.md`: `uv tool install` needs at least one executable to
link into `~/.local/bin/`, so a pure library is refused by design. This file holds the
proof case, the mode decision table, and the validated workarounds.

`uv tool install` requires at least one executable to link into `~/.local/bin/`.
Pure libraries expose only an importable module, so the install is refused by design.

Proven case (2026-09-16): `uv tool install python-docx` resolved and installed
`python-docx==1.2.0` plus `lxml==6.1.3` plus `typing-extensions==4.16.0`, then removed
the tool itself (`No executables are provided by package python-docx; removing tool`)
and errored with `Failed to install entrypoints for python-docx`. Nothing stays installed.

## Decision table, which uv mode for a Python package

| Package kind | Mode | Example |
|---|---|---|
| Ships a CLI (has entrypoints) | `uv tool install <pkg>` | `uv tool install ruff` |
| Pure library, one-off script | `uv run --with <pkg>` (ephemeral env, cache-backed, zero residue) | `uv run --with python-docx python3 script.py` |
| Pure library, repeated use | Dedicated persistent venv | `uv venv ~/.local/share/uv/<name>` plus `uv pip install --python <venv>/bin/python <pkg>` |

## python-docx in `uv run` mode

Validated on a real 2.8 MB .docx (174 paragraphs, 8 images):

```bash
uv run --with python-docx python3 -c "import docx; print(docx.__version__)"   # 1.2.0
uv run --with python-docx python3 /tmp/docx_inventaire.py                     # para-by-para inventory
uv run --with python-docx python3 /tmp/docx_fix.py                            # run-preserving edits
```

## typesafe-sdk in `uv run` mode

Validated import-only (pure API client library, no entrypoints, same class as python-docx):

```bash
uv run --with typesafe-sdk python3 -c "import typesafe_sdk; print(typesafe_sdk.__name__)"   # typesafe_sdk
```

Pattern for TypeSafe API work: `uv run --with typesafe-sdk python3 script.py` with `TYPESAFE_API_KEY` from the environment (see `typesafe-ai` skill, `k-clis` `curls --provider typesafe`). Never `uv tool install` a pure library (proven python-docx case above: zero executables, install removed).

## Never work around with `--system`

Never work around with `--system` or `pip --break-system-packages` (PEP 668 lock is intentional).
A classic `python3 -m venv` can also fail when `ensurepip` is missing (Python 3.14 needs the
`python3.14-venv` apt package), which is heavier than needed for a throwaway lib.