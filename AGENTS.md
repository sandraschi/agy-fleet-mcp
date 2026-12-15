# Agent guide — agy-fleet-mcp

## Role

**Config plane** for Antigravity CLI MCP JSON — not an `agy` subprocess wrapper (see PyPI `agy-mcp`).

## Before coding

1. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
2. Never default `dry_run=false` on sync/budget tools.
3. Port default **10825** — do not use 10793 (avatar-mcp).

## Key files

| Path | Purpose |
|------|---------|
| `src/agy_fleet_mcp/server.py` | MCP tools |
| `src/agy_fleet_mcp/sync.py` | Merge/replace/budget |
| `src/agy_fleet_mcp/paths.py` | Config location IDs |
| `src/agy_fleet_mcp/config_store.py` | JSON read/write + backup |
| `src/agy_fleet_mcp/validate.py` | Command validation |
| `manifest.json` | MCPB identity |

## Adding a tool

1. Implement logic in appropriate module.
2. Register `@mcp.tool()` in `server.py`.
3. Update `docs/TOOLS.md` and `manifest.json`.
4. Add `assets/prompts/examples.json` entry.

## Tests

```powershell
uv run pytest
uv run ruff check src/ tests/
```

## Docs

Fleet standard: short `README.md`, staged `docs/`, root `INSTALL.md`, `PRD.md`, `CHANGELOG.md`.


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
