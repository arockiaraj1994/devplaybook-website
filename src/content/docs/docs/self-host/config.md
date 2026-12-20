---
title: Configuration
description: Every environment variable, and the two switches config.toml carries.
sidebar:
  order: 2
---

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `MCP_HOST` | `127.0.0.1` | Bind address. Keep the backend private. |
| `MCP_PORT` | `8420` | Host HTTP port (mapped to 3000 in the container). |
| `MCP_CONFIG` | `mcp/config.toml` | Override the config file path. |
| `MCP_DB_PATH` | `~/.local/share/dev-playbook/metrics.db` | SQLite file for metrics, auth and standards. |
| `MCP_INACTIVE_DAYS` | `2` | Days without a tool call before a user counts as inactive. |
| `MCP_SERVER_LABEL` | `dev-playbook` | Display name in the dashboard and MCP registration. |
| `MCP_ADMIN_USER` | `admin` | Default admin username, seeded on first boot. |
| `MCP_ADMIN_PASSWORD` | `admin` | Admin password, seeded on first boot. Use a strong unique password on shared deployments. |
| `MCP_EDITOR` | `claude-code` | Under `--stdio`, the client name recorded in telemetry. Over SSE this comes from the `User-Agent`. |
| `MCP_STANDARDS_SEED` | Unset | Seed loaded into the standards tables on first boot, only when they are empty. |
| `MCP_TEMPLATE_CACHE` | `~/.cache/dev-playbook-templates` | Extra template pack search path, searched before the bundled packs. |
| `MCP_AUTH_MODE` | Built-in on shared listeners | Select `builtin`, `external` or `manual`. |
| `MCP_OAUTH_RESOURCE` | Unset | Canonical public HTTPS URL ending in `/mcp`. |
| `MCP_AUTH` | On for shared listeners | Require authentication. |
| `MCP_SCAFFOLD` | On locally, off for shared OAuth | Expose the creation tool. |
| `MCP_LOG_QUERIES` | Off | Set to 1 to log search and workflow text. |

See [authentication and tokens](/docs/self-host/auth/) for proxy and identity provider settings. Environment variables override `[enable]` switches in `config.toml`. Compose stores data in the playbook-data volume at `/data/metrics.db`. Source installs respect XDG_DATA_HOME and retain existing databases under `mcp/data`.
