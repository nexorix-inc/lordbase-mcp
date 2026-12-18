# LordBase MCP

[LordBase](https://lordbase.com/) is a full-stack Backend-as-a-Service (BaaS) by Nexorix, combining managed databases, PostgreSQL Data API, SyAuth authentication, File Storage, Realtime and Managed Functions. The MCP connector provides database and Data API management tools. [Explore the backend platform](https://lordbase.com/en/blog/lordbase-full-stack-baas/).

Manage hosted PostgreSQL, Redis and MongoDB from ChatGPT, Claude and compatible IDEs through the LordBase Model Context Protocol (MCP) server. List workspaces and databases, inspect health and metrics, browse data, create backups and perform permitted database operations from your assistant.

Published by [Nexorix](https://github.com/nexorix-inc), the publisher of [LordBase](https://lordbase.com/).

This repository contains **integration documentation, public tool metadata and client configuration examples**. The hosted server implementation is proprietary and is not distributed here. There is no local server or npm package to install from this repository.

| Connection | Value |
| --- | --- |
| Endpoint | `https://api.lordbase.com/e/v1/mcp/` |
| Transport | Streamable HTTP with JSON responses |
| Authentication | LordBase OAuth or a scoped developer token |
| Official MCP Registry name | `com.lordbase/lordbase` |
| Engines | PostgreSQL, Redis, MongoDB; individual features depend on engine and plan |
| Plans | MCP is included in every LordBase plan, including Free; quotas still apply |
| Hosting | Customer databases and backups are currently in Finland. Morocco and region selection are planned, not available yet |

## Quick start

### ChatGPT

Open the app directory, search for **LordBase**, select **Connect**, sign in to LordBase and review the requested permissions. Start with **Read only**. Availability and interface details depend on your client and account. [ChatGPT guide](https://lordbase.com/en/blog/manage-databases-from-chatgpt/).

### Claude

In Claude's connector settings, select LordBase if available or add the custom connector URL `https://api.lordbase.com/e/v1/mcp/`. Sign in to LordBase and start with **Read only**. [Claude guide](https://lordbase.com/en/blog/manage-databases-from-claude/).

### VS Code, Cursor and Claude Code

Create a dedicated developer token in the LordBase dashboard under **Settings**. Begin with `read_workspaces`, `read_databases` and `read_backups`.

- **VS Code:** copy [examples/vscode.mcp.json](examples/vscode.mcp.json) into your local `.vscode/mcp.json`, merging it with any existing configuration. VS Code prompts for the token using a password input.
- **Cursor:** use [examples/cursor.mcp.json](examples/cursor.mcp.json) in your local `~/.cursor/mcp.json`, merging it with any existing configuration. Replace the placeholder only in your local configuration. Never commit a real token.
- **Claude Code:** after setting `LORDBASE_TOKEN` locally to your scoped token, add the remote server:

```bash
claude mcp add --transport http lordbase https://api.lordbase.com/e/v1/mcp/ \
  --header "Authorization: Bearer ${LORDBASE_TOKEN}"
```

[IDE setup guide](https://lordbase.com/en/blog/manage-databases-from-ide/) · [Complete authentication and scope reference](https://lordbase.com/docs/integration/ai-assistants/).

Other clients need Streamable HTTP and either the MCP OAuth flow or a custom Authorization header. OAuth protected-resource discovery is at `https://api.lordbase.com/.well-known/oauth-protected-resource`.

## First read-only workflow

1. Ask: **List my LordBase workspaces.**
2. Choose the intended workspace, then ask: **List the databases in this workspace.**
3. Choose a database, then ask: **Check its health and show its current metrics.**
4. Ask: **List the backups for this database.**

Read-only access can expose application data. Choose the account, workspace and permissions deliberately. Do not share customer records or tool output in public issues.

To disconnect, revoke the assistant's token in the LordBase dashboard under **Settings**.

## Use the PostgreSQL Data API

Reconnect LordBase with **Manage Data API projects** to request a project, follow provisioning and inspect or wake the API. Basic and Pro support self-service activation for eligible new PostgreSQL projects. Enterprise access is arranged with LordBase. For a developer token, use `read_data_api` to inspect projects and `manage_data_api` to request, retry or wake them, in addition to the workspace and database scopes you need.

To work with application records, choose **Read application data** or **Read and write application data**, select the project and sign in through SyAuth. This authorization uses the published Data API contract and PostgreSQL row-level security. The write option allows changes to published resources after you confirm the operation. Clients configured with a static developer token use the management tools. Application access requires a client that supports the OAuth sign-in.

[Data API guide](https://lordbase.com/docs/api/data-api-pilot/)

## Tools

[mcp-tools.json](mcp-tools.json) lists 46 management tools and 8 project-scoped application tools, with schemas and annotations. Authenticated `tools/list` discovery shows the tools available for your connection. The table below covers the general database tools.

| Tool | Description | Required token scopes | Operation |
| --- | --- | --- | --- |
| `get_plan` | Read account limits and current usage when checking capacity. No subscription catalogue or checkout. | `read_workspaces` | read |
| `list_workspaces` | Workspaces you own and workspaces you are a member of. | `read_workspaces` | read |
| `create_workspace` | Create a workspace (a project that groups databases). | `write_workspaces` | write |
| `list_databases` | Databases of a workspace (creating, active or paused). | `read_databases` | read |
| `get_database` | One database: engine, status, size, limits, allowlist. | `read_databases` | read |
| `create_database` | Provision a PostgreSQL, Redis or MongoDB database in a workspace. It can take a minute. If the call times out, check list_databases before trying again. | `write_databases` | write |
| `pause_database` | Pause an active database. It refuses connections until resumed. Not a backup. | `write_databases` | changes availability |
| `resume_database` | Resume a paused database. | `write_databases` | write |
| `clone_database` | Copy a PostgreSQL or MongoDB database into a new database in the same workspace (plan permitting). | `write_databases` | write |
| `get_connection_details` | Read host, port and database name when connecting an application. Credentials and connection strings are omitted; retrieve them in the dashboard. | `write_databases` | connection metadata |
| `list_database_users` | Users of one database and their permissions. | `read_databases` | read |
| `create_database_user` | Create a database user for an application. The password is omitted from MCP; retrieve credentials in the dashboard. | `write_databases` | write |
| `list_backups` | Backups of a database, newest first, with status and expiry. | `read_backups` | read |
| `create_backup` | Start a backup. It runs in the background: check list_backups until it is completed. | `write_backups` | write |
| `restore_backup` | Restore a completed backup over its database, or into another database of the same engine. This REPLACES the target's data. Confirm with the user first. Follow with get_restore_status. | `write_backups` + `write_databases` | replaces data |
| `get_restore_status` | Progress of a restore job (pending, running, completed or failed). | `read_backups` | read |
| `list_backup_schedules` | Scheduled backups of a database. | `read_backups` | read |
| `create_backup_schedule` | Create a recurring backup (UTC). Weekly needs day_of_week (0 = Monday), monthly needs day_of_month. | `write_backups` | write |
| `get_metrics` | Live metrics of a database: connections, size, engine statistics. | `read_databases` | read |
| `get_metrics_history` | Stored metric samples over the last hours. | `read_databases` | read |
| `check_health` | Whether the database answers and is healthy. | `read_databases` | read |
| `get_query_analytics` | PostgreSQL query statistics summary (pg_stat_statements). | `read_databases` | read |
| `list_slow_queries` | PostgreSQL queries whose mean time is above a threshold. | `read_databases` | read |
| `list_active_queries` | PostgreSQL queries running right now. | `read_databases` | read |
| `get_pooling_status` | PostgreSQL connection pool state and statistics. | `read_databases` | read |
| `list_tables` | Tables (PostgreSQL), collections (MongoDB) or keys (Redis) of a database. | `read_databases` | read |
| `read_table` | Rows of a table or collection, or the value of a Redis key. | `read_databases` | read |
| `run_query` | PostgreSQL: SQL text. Redis and MongoDB: a JSON-encoded command (see the LordBase editor docs). A query can CHANGE REAL DATA: show it to the user and get their agreement before any write. | `write_databases` | can change data |
| `list_extensions` | Available, installed and allowed PostgreSQL extensions. | `read_databases` | read |
| `enable_extension` | Enable an allowed PostgreSQL extension (see list_extensions). | `write_databases` | write |
| `list_audit_logs` | Management and editor events of a database, newest first. | `read_databases` | read |

### Permissions and effects

- LordBase enforces developer-token scopes, workspace roles and plan quotas on the server. OAuth offers read-only or read-and-manage access; review the consent page before allowing access.
- `run_query` requires `write_databases` even for a SQL read. PostgreSQL members are limited to read-only SQL; owners/admins may write. Redis and MongoDB commands require an owner or admin.
- `restore_backup` replaces data on the selected target. `pause_database` interrupts availability. Use a deliberately selected disposable target when testing changes.
- `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint` are metadata for the client. Annotations do not guarantee a universal confirmation dialog. Approval behavior depends on the assistant's policy.
- Passwords and connection strings are omitted from MCP results. Retrieve application credentials from the LordBase dashboard.
- Database/workspace/user deletion, membership management, billing and token management are not exposed through MCP. Use the dashboard for those operations.

## Documentation

- [MCP setup, scopes and full tool reference](https://lordbase.com/docs/integration/ai-assistants/)
- [MCP protocol reference](https://lordbase.com/docs/api/mcp/)
- [ChatGPT workflow](https://lordbase.com/en/blog/manage-databases-from-chatgpt/)
- [Claude workflow](https://lordbase.com/en/blog/manage-databases-from-claude/)
- [VS Code, Cursor and Claude Code](https://lordbase.com/en/blog/manage-databases-from-ide/)
- [Security, hosting and limits](https://lordbase.com/en/trust/)
- [Plans and pricing](https://lordbase.com/en/plans/)

## Verification and limitations

[Anonymized read-only protocol observations from 2 December 2026](mcp-readonly-check-2026-12-02.json) document the scope of checks actually performed. These observations do not establish every client's native end-to-end behavior and are not an independent security audit, uptime measurement or recovery test.

[CHANGELOG.md](CHANGELOG.md) tracks changes to this integration repository. Its versions are documentation releases, separate from the hosted server's registry version and deployment lifecycle. A documentation release does not imply a server-code release.

## Support and reporting

Use [GitHub issues](https://github.com/nexorix-inc/lordbase-mcp/issues) for public documentation or configuration problems. Include the client and version, expected behavior and a sanitized error. Remove tokens, passwords, connection strings, account identifiers and customer data.

For account-specific support or a private security report, contact **contact@nexorix.com**. See [SECURITY.md](SECURITY.md). Please do not post security findings containing private details in a public issue.

## Licensing

LordBase is a proprietary hosted service. Public access to this integration repository does not grant an open-source license to the server or these materials. See [LICENSING.md](LICENSING.md).
