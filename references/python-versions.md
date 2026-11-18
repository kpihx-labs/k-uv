# UV Version, Configuration & Python Versions

Moved out of `SKILL.md` on 2026-10-03 (334 lines, over the 300-line cap). The rules that
govern these states stay in `SKILL.md` (`## Philosophy — UV-First`, pyproject sovereignty,
never pin Python versions). This file is the inventory of what this workstation actually
has, as of 2026-10-03.

## UV Version & Configuration

| Property | Value |
|----------|-------|
| **Binary** | `~/.local/bin/uv` |
| **Version** | `uv 0.10.3` |
| **Cache** | `~/.cache/uv/` |
| **Python downloads** | `~/.local/share/uv/python/` |
| **Tools** | `~/.local/share/uv/tools/` |
| **No config file** | `~/.config/uv/uv.toml` does not exist — pure defaults |

## Python Versions

### System (read-only)

| Version | Path | Installed via |
|---------|------|---------------|
| Python 3.14.4 | `/usr/bin/python3.14` → `/usr/bin/python3` | Ubuntu 26.04 apt |

### Managed by uv

| Version | Path |
|---------|------|
| Python 3.12.12 | `~/.local/share/uv/python/cpython-3.12.12-linux-x86_64-gnu/` |
| Python 3.11.14 | Removed 2026-09-29 after its last consumer (`nbconvert`) was migrated to Python 3.12.12. |

Python 3.12.12 is the default uv-managed Python (used by all project venvs and uv tools).

### Available for download

```bash
uv python install 3.10    # 3.10.19
uv python install 3.13    # 3.13.12
uv python install 3.15    # 3.15.0a6 (pre-release)
uv python install pypy     # PyPy 3.11, 3.10, 3.9, 3.8
uv python install graalpy  # GraalPy 3.12, 3.11, 3.10, 3.8
```