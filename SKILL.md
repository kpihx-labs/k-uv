---
name: k-uv
description: >
  KπX UV/Python ecosystem — comprehensive inventory of uv tools, managed Python
  versions, virtual environments, and the uv-first philosophy governing all
  Python operations. Load before any Python install, uv tool management, venv
  audit, or Python environment debugging.
metadata:
  author: KpihX
  scope: operations
---

# KπX — UV/Python Ecosystem

> **Rules that enforce uv-first:**
> - `rules/uv-first.md` — All Python operations MUST use uv. Never pip. Never system Python.
> - `rules/audit-commands.md` — `uv` not `pip`. For standalone `.agents` work, propose `make check`; never run that kernel check without KπX's explicit request or validation. Project checks follow their own workflow.
> - `rules/file-governance.md` — Single source of truth, `.agents/` centralization.

> **Related skills:** `k-project` (project init with uv) · `k-ubuntu` (uv tool table per machine) · `k-nvim` (uv-nvim Python provider venv) · `k-clis` (CLI registry routing) · `k-hermes` (uv tool hermes-agent extra deps) · `k-final` (`uv tool install --editable .` in closure)

---

## Philosophy — UV-First

**No pip, no pyenv, no system Python modifications. Ever.**

| Context | Rule |
|---------|------|
| **CLI tools** | `uv tool install <pkg>` — each tool gets its own isolated venv |
| **Projects** | `uv init --package` + `uv add` + `uv sync` — project-local `.venv` |
| **Scripts** | `uv run --with <pkg>` or `uv run` from project root |
| **System Python** | NEVER touch `/usr/bin/python3` — it is read-only (PEP 668 enforced) |
| **pip** | NEVER — `pip3` is system-locked by PEP 668 |
| **pyenv** | PURGED — all tools migrated to uv |

**One exception:** `--break-system-packages` for cleaning up legacy pip-installed packages from user site (`~/.local/lib/`). This is a **migration tool only** — never for new installs.

## Reproducible project environments and hardware

- A persistent project environment is defined by its `pyproject.toml` and generated `uv.lock`. Never use ad-hoc, imperative commands when reproducibility is required.
- **🔴 pyproject sovereignty (GRAVÉ, 2026-10-01):** `pyproject.toml` is created by `uv init --package` (or `uv init --package <name>`), NEVER hand-written, NEVER copied from a template (`k-project/assets/pyproject.toml` deleted 2026-10-01). Its `[project] dependencies` section is NEVER edited by hand: declare packages ONLY with bare `uv add <pkg>` (zsh globs: quote extras, e.g. `uv add "kagglehub[extra]"`).
- **Never add any version constraint, ever (GRAVÉ, 2026-10-01):** no `uv add "pkg>=1.2"`, no `pkg==1.2`, no `~=`, no upper bound. Bare name only: uv resolves, uv locks, uv manages the version. Legacy `>=` floors already present stay untouched until a genuine conflict forces a change; conflict/test fixes, metadata and that forced floor healing are the ONLY allowed manual pyproject edits. Converge drift with `uv lock --upgrade-package <name>`, never by adding constraints.
- Never pin Python versions: no `.python-version`, never manually tighten `requires-python`; leave the value `uv init` generated (fleet default `>=3.12`) to prevent unnecessary interpreter duplicates.
- Structure AI/PyTorch projects following `~/Labs/Explore/lab/pyproject.toml` and `~/Labs/KpihX-Labs/AI/nobg/pyproject.toml`:
  - Split hardware profiles into mutually exclusive extras (`cpu`, `xpu`, `cuda`) via `[project.optional-dependencies]`.
  - Declare PyTorch wheel repositories with `[[tool.uv.index]]` (marking `pytorch-cpu` and `pytorch-cuda` as `explicit = true`, while keeping `pytorch-xpu` implicit for transitive Intel dependencies).
  - Bind accelerator wheels per extra under `[tool.uv.sources]`.
  - Enforce backend mutual exclusion with `conflicts` under `[tool.uv]`.
  - Two worked shapes of exactly that skeleton ship as assets (standalone tool envs, `package = false` + `conflicts` + the same index/sources layout): `assets/pyproject.docling.toml` (Docling parser CLI, `docling[asr,format-video]`) and `assets/pyproject.accelerate.toml` (Hugging Face Accelerate CLI). Read them as references for the structure; the sovereignty rule above still applies to any real project `pyproject.toml`.
- On this machine (Intel Core Ultra / Arc Graphics iGPU), always install and verify on native XPU:
  - Verify that `torch.__version__` carries `+xpu`.
  - Verify that `torch.xpu.is_available()` returns `True`.
  - Ensure zero CUDA/NVIDIA distribution bloat is pulled into the environment.
- Cache accounting rule: `du -sh` measures accessible file sizes and double-counts hardlinks across environments. Always evaluate true disk usage by inspecting filesystem available blocks (`df -h`) and using `uv cache prune` to remove unreachable blobs. Detailed doctrine in `references/environment-storage.md`.

## Global tools over per-project dev-deps (GRAVÉ, 2026-09-29 unification)

- CLI linters, typecheckers and formatters (`ruff`, `pyright`, `nbconvert`, `jupytext`) live as **global uv tools at latest**, never in project `dev` groups. Verified 2026-09-29: `ruff` removed from 19 project locks, `pyright` from 8, all 20 project checks green on the global binaries.
- Makefiles call the global binary directly (`ruff check .`, `pyright --pythonpath .venv/bin/python .`); the `--pythonpath` flag points global pyright at the project venv (it cannot auto-detect it).
- Project `[tool.ruff]` / `[tool.pyright]` **config stays in the repo** (config is not installation; global tools read it from CWD).
- `pytest`, `pytest-asyncio`, `coverage` stay per-project: the test runner must import project code with the project interpreter.
- Platform CLIs mirror the same split: `kaggle` 2.2.4 as a global uv tool (terminal ops, registered in `k-clis`), its Python library `kagglehub` as a project dependency added with a bare quoted `uv add "kagglehub[extras]"` (zero constraints; live in `Explore/lab` and `Explore/sciencurious`).
- Floor rule that forces convergence: `uv lock` is minimal-change, so an old locked version survives any compatible floor. To unify, **raise the floor above the old version** (e.g. `ipykernel>=7.4.0` converged 6 projects + tool to one 7.4.0), or use targeted `uv lock --upgrade-package <name>`. Never `==`. **Superseded 2026-10-01 for NEW deps: introduce no floor at all, bare `uv add` only (pyproject sovereignty above); floor-raising stays valid only when healing pre-existing legacy floors.**
- No version bounds of any kind (2026-10-01): no minor upper bounds (`rich>=14,<15`, `websockets>=15,<16` removed 2026-09-29) and no major-wide guards either (`pydantic<3`, `typer<1` allowance WITHDRAWN: any bound is a constraint). Bare `uv add` only, see pyproject sovereignty above.
- Fleet `requires-python` floor is `>=3.12` (a wider floor like `>=3.8` forces universal resolution and forked multi-version locks, proven on k-vpn). No `.python-version` pins.
- Editable uv tools (`k-vpn`, `inkterop`, `k-nobg`, `k-com`, `k-openvino`) must be **reinstalled after their source lock changes**, otherwise the tool env keeps the old copies alive in cache.

---

## Libraries Without Entrypoints (no CLI)

`uv tool install` requires at least one executable to link into `~/.local/bin/`, so a
pure library is refused by design (proven: `python-docx` install removed itself). Which
uv mode for which package kind, the `uv run --with` one-off and dedicated-venv patterns,
the validated `python-docx` and `typesafe-sdk` invocations, and why `--system` /
`pip --break-system-packages` / `python3 -m venv` are never the answer →
**`references/libraries-without-entrypoints.md`**.

---

## UV Version, Configuration & Python Versions

Binary `~/.local/bin/uv` · version `uv 0.10.3` · cache `~/.cache/uv/` · managed
interpreters `~/.local/share/uv/python/` · tools `~/.local/share/uv/tools/` · no
config file (`~/.config/uv/uv.toml` does not exist, pure defaults).

Fleet default interpreter: `>=3.12` from `uv init` (never pin). System Python 3.14.4 is
read-only; uv-managed 3.12.12 backs every project venv and tool. Full tables of the uv
config, installed interpreter paths, the 3.11.14 removal, and every downloadable version
(3.10 / 3.13 / 3.15 / pypy / graalpy) → **`references/python-versions.md`**.

---

## UV Tools — Complete Inventory

All tools are installed via `uv tool install`. Each lives in `~/.local/share/uv/tools/<name>/` and exposes binaries in `~/.local/bin/`.

### Code Intelligence (LOOM)

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `loom-tool` | v0.7.1 | `loom` (CLI only — `loom-mcp` binary exists but NOT used, no MCP since 2026-08-24) | Persistent code graph index — cross-session code search |

### Linting & Type Checking

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `ruff` | v0.16.0 | `ruff` | Fast Python linter + formatter (replaces flake8 + isort + black) |
| `pyright` | v1.1.411 | `pyright`, `pyright-langserver`, `pyright-python`, `pyright-python-langserver` | Python static type checker |

### MCP Servers (stdio)

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `hermes-agent` | v0.15.2 | `hermes`, `hermes-acp`, `hermes-agent` | Persistent memory daemon, cron-driven |
| `k-vpn` | v1.0.0 | `k-vpn` | VPN MCP server — KpihX-owned |
| `ts-proxy` | v1.1.0 | `ts-proxy` | Tailscale API + HITL proxy |

> **Purged tools** (`desk-mcp`, `k-mail-mcp`, `mail-mcp`, `mistral-vibe`, `tick-mcp`): see `references/purged.md` (kept for the record, never deleted).

### Language & Dev Tools

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `basedpyright` | v1.39.9 | `basedpyright`, `basedpyright-langserver` | Python type checker (fork of pyright) |
| `gnome-extensions-cli` | v0.11.0 | `gext`, `gnome-extensions-cli` | GNOME extensions manager CLI |
| `inkterop` | v0.1.0 | `inkterop` | Editable GitHub/GitLab fork at `~/Labs/KpihX-Labs/Proxies/inkterop/core`; Saber `.sba`/`.sbn2` to PDF/SVG; the Saber-correct flags are `--fidelity exact --normalize native` (workflow documented in skill `k-ink`). Upstream core declares Hatchling, which `uv` invoked in its isolated build. |
| `jupyterlab` | v4.6.4 | `jupyter`, `jupyter-lab`, `jupyter-nbconvert`, `jupyter-dejavu`, `jupytext`, `jupytext-config`, `jupyter-labextension`, `jupyter-labhub`, `jupyter-migrate`, `jupyter-troubleshoot` | Single centralized Jupyter stack: lab 4.6.4 + nbconvert 7.17.1 + jupytext 1.19.5, merged 2026-09-29 from the former `nbconvert` and `jupytext` tools (both uninstalled). |
| `litellm` | v1.82.1 | `litellm`, `litellm-proxy` | Unified LLM proxy (100+ providers) |

> **Jupyter centralization (KπX, 2026-09-29): one tool, one Jupyter, never a copy in a venv.**
> Install line (uv exposes only the target package's binaries, hence `--with-executables-from`):
> `uv tool install "jupyterlab>=4" --with "nbconvert>=7" --with "jupytext>=1.19" --with-executables-from jupyter-core --with-executables-from nbconvert --with-executables-from jupytext`
> **Project rule:** base deps keep ONLY `ipykernel` (the kernel must live in the project venv so it sees torch/pandas/etc.);
> never declare `jupyter` / `jupyterlab` / `notebook` / `nbconvert` in a project pyproject, because the front-end is the global tool.
> Exception: code importing `nbconvert`/`nbformat` as a **library** (e.g. `ipynb-pdf`) keeps them as runtime deps.
> Orphan purge done: user `python3` kernel pointing at pyenv 3.14.2 removed; the remaining `python3` spec is the tool's own bundled fallback.

### Media & AI

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `asciinema` | v2.4.0 | `asciinema` | Terminal session recorder (text-based `.cast`) |
| `ollama-ipex` | v0.2.2 | `ipex`, `ollama-ipex` | Ollama Intel Arc GPU extension |
| `tg` (deprecated) | v0.2.0 | `tg` | **Replaced by `tg-proxy`** — see `k-tg` skill. Deprecated, project directory removed. |
| `yt-dlp` | v2026.7.4 | `yt-dlp` | YouTube/video downloader |

> **EOL, do not install:** `intel-extension-for-pytorch` (IPEX) is archived since March 2026 with no further releases. Intel moved XPU support into native PyTorch (`torch` from the `pytorch-xpu` index, `torch.xpu.is_available()`). Any pyproject still pinning IPEX must drop the dep; the copy-paste template in `k-ai` is already purged.

### Data & Databases

| Tool | Version | Binaries | Purpose |
|------|---------|----------|---------|
| `sqlite-utils` | v4.2.1 | `sqlite-utils` | SQLite power CLI: inspect, query (JSON/CSV output), transform, insert. Companion to the apt `sqlite3` binary (see `k-clis`). |

`sqlite-utils` 4.x takes the subcommand BEFORE the path (`sqlite-utils tables my.db`).
The old order (`sqlite-utils my.db tables`) is parsed as SQL and fails with
`near "tables": syntax error`. For live WAL databases (e.g. opencode.db), probe
read-only only: `tables`, `schema`, `query "SELECT ..."`, `rows`. Never write.

---

## Virtual Environments

### Project venvs (all Python 3.12.12)

| Project | Path | Status |
|---------|------|--------|
| `O/engine` | `~/Labs/KpihX-Labs/O/engine/.venv` | Empty (no pip packages) |
| `Fluid/ts_proxy` | `~/Labs/KpihX-Labs/Fluid/ts_proxy/.venv` | Empty |
| `colab` | `~/Labs/KpihX-Labs/colab/.venv` | Has deps via `uv sync` |
| `test` | `~/Labs/KpihX-Labs/test/.venv` | Empty |

### Dedicated venvs

| Venv | Path | Python | Contents |
|------|------|--------|----------|
| **nvim** | `~/.local/share/nvim/uv-nvim/.venv` | 3.12.12 | 28 packages: pynvim, jupyter-client, cairosvg, pyzmq, etc. |
| **antigravity** | `~/.local/share/uv/antigravity-env` | 3.12.12 | 43 packages: google-antigravity, google-genai 2.14.0, google-auth, mcp, etc. |

### k-meta scripts venv

`~/Labs/KpihX-Labs/.agents/skills/k-meta/scripts/.venv` — Python 3.12.12 via uv.

---

## Migration History

> **Full operation log with detailed tables:** `k-ubuntu/references/log.md`

This skill is the **inventory** — what exists now. For the record of **what was removed, when, and why** (pip purges, tool migrations, apt removals), see the Ubuntu workstation's operation log at `k-ubuntu/references/log.md`.

Key migrations:
- **2026-07-24** — Global pip purge: manim, rich, google-antigravity/genai/auth, pynvim (apt), yt-dlp (→ uv tool). See `k-ubuntu/references/log.md` for full table.
- **2026-05-31** — UV tool purge: 7 unused tools removed (grip, huggingface-hub, etc.) in k-optim pass. See `k-context/references/log.md`.

---

## Key Commands Reference

### UV Tool management

```bash
uv tool list                    # List all tools
uv tool install <pkg>           # Install a new tool
uv tool install --force <pkg>   # Overwrite if binary exists
uv tool install --editable .    # Install local project in dev mode
uv tool install --reinstall <pkg>  # Reinstall
uv tool uninstall <pkg>         # Remove
uv tool list --show-paths       # Show with install paths
```

### UV Python management

```bash
uv python list                  # List all available Pythons
uv python list --only-installed  # Only installed ones
uv python install <version>     # Download + install a Python
uv python find                  # Show the Python uv resolves by default
```

### UV Venv management

```bash
uv venv                         # Create .venv in current dir
uv venv ~/.local/share/uv/<name>  # Create named venv elsewhere
uv pip list                     # List packages in current venv
uv pip list --python <path>     # List packages in specific venv
uv sync                         # Sync from pyproject.toml
uv add <pkg>                    # Add dependency + sync
```

### Health checks

```bash
uv tool list --show-paths       # Verify all tools
which <tool> && <tool> --version  # Check a specific tool
uv python list --only-installed  # Verify Pythons
# Check project venvs:
for d in ~/Labs/KpihX-Labs/*/; do [ -f "$d/.venv/bin/python" ] && echo "$d"; done
```

### Package Publication (PyPI)

Python packages inside the KpihX-Labs workspace are published using `uv publish`.

*   **If a Makefile exists:** Run the publication command inside a secure subshell using the `with-env` helper:
    ```bash
    with-env make uv-publish
    ```
*   **If no Makefile exists:** Create the `uv-publish` target in the project's `Makefile`:
    ```makefile
    uv-build:
    	@rm -rf dist/
    	@$(UV) build

    uv-publish: uv-build
    	@if [ -z "$$UV_PUBLISH_TOKEN" ]; then \
    		echo "❌ Error: UV_PUBLISH_TOKEN is not set. Run with: with-env make uv-publish"; \
    		exit 1; \
    	fi \
    	@$(UV) publish
    ```

---


