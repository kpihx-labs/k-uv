# k-uv — Purged Tools (Archive)

> **Purpose:** Tools that were installed via `uv tool install` and later **purged**. Kept for the historical record — never deleted (GRAVÉ). Purge date: 2026-08-14, per KπX directive to keep only `*-proxy` (real CLIs) and remove agent/MCP runtimes.

## Purged 2026-08-14

| Tool | Binaries | Purpose | Reason |
|------|----------|---------|--------|
| `desk-mcp` | `desk-mcp` | Desktop environment MCP server | Purged — MCP (only `*-proxy` CLIs kept) |
| `k-mail-mcp` | `mail-admin`, `mail-mcp` | Mail MCP server (Zimbra) — KpihX-owned | Purged — use `mail-proxy` (real CLI) |
| `mail-mcp` | `mail-admin`, `mail-mcp` | Mail MCP server (older) | Purged — use `mail-proxy` (real CLI) |
| `mistral-vibe` | `vibe`, `vibe-acp` | VIBE agent runtime — Mistral model | Purged — agent CLI purge |
| `tick-mcp` | `tick-admin`, `tick-mcp` | TickTick MCP server | Purged — use `tick-proxy` (real CLI) |

> Related: `k-node/references/purged.md` (npm-global purges) · `k-code` (purged Zed/AGY references).
