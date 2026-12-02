# Syncbox Roadmap

## Web desktop and apps

- Evolve the web UI into a desktop-like Syncbox experience while preserving the existing website and file-sync flow.
- Organize built-in and future plugin apps as independent apps within the desktop shell.
- Define plugin documentation and an SDK before enabling third-party plugin loading.

## MCP integration

- Add an MCP server with a per-user, per-client enable/disable toggle.
- MCP clients must act only within the connected user's existing permissions. MCP must not grant server-wide access or bypass authorization boundaries.
- Scope file operations to resources owned by, or explicitly accessible to, the connected user. An MCP client deleting files must affect only files that user is authorized to delete—not other users' or system files.
- Require explicit confirmation for destructive operations, showing the affected files before deletion.
- Keep client access and requested capabilities narrowly scoped; never expose bearer tokens to MCP clients.
