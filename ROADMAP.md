# Syncbox Roadmap

## Web desktop and apps

- Evolve the web UI into a desktop-like Syncbox experience while preserving the existing website and file-sync flow.
- Make the **Files** app the central Dropbox/Nextcloud-style experience for browsing, uploading, downloading, organizing, sharing, and syncing files, integrated into the desktop shell.
- Keep file synchronization between users' devices a core Files capability; make sync status, conflicts, and offline or unavailable states understandable from the app.
- Organize built-in and future plugin apps as independent apps within the desktop shell.
- Let plugins register as desktop apps with a display name and the metadata needed by the app launcher. Integrate plugin management and configuration into the **Settings** app under a **Plugins** section; define the plugin lifecycle, permissions, compatibility, documentation, and SDK before enabling third-party plugin loading.
- Provide a documented, versioned API and SDK so developers can build and integrate their own desktop apps for Syncbox. Define app registration and manifests, desktop-shell integration, authentication, permission-scoped access to Syncbox services, lifecycle and compatibility guarantees, and developer tooling; enforce authorization in the Go backend.
- Make the **Settings** app the central place for user and administrator settings, exposing admin-only controls according to the current user's authorized role.
- On first launch, assign the administrator role to the first account created. Support creating custom roles afterward, with explicit permissions and access controls; enforce authorization on the Go backend rather than relying on UI visibility alone.
- Build the UI with **Vue and Vite**, integrated with the Go backend; Go remains responsible for server-side APIs and services. Use a Node.js-based frontend build for Vite, but keep production deployment straightforward by bundling built assets with the Go application or serving them locally.
- Build a polished NAS desktop interface with a consistent app launcher, taskbar, window/workspace handling, keyboard-accessible dialogs and menus, responsive layouts, and light/dark themes. Use CSS transitions and restrained motion; keep file browsing fast and familiar.
- Use **Tokyo Night Dark** as the initial dark-theme visual direction: deep blue-black surfaces, cool blue/cyan accents, and restrained violet highlights, with clear contrast and accessible focus states. Keep colors as CSS custom properties so themes can evolve; retain a light theme and do not sacrifice readability for aesthetic fidelity.
- Keep dependencies auditable and bundle assets locally where practical. Prefer accessible, reusable Vue components while keeping the desktop shell and visual identity custom to Syncbox.

## MCP integration

- Add an MCP server with a per-user, per-client enable/disable toggle.
- MCP clients must act only within the connected user's existing permissions. MCP must not grant server-wide access or bypass authorization boundaries.
- Scope file operations to resources owned by, or explicitly accessible to, the connected user. An MCP client deleting files must affect only files that user is authorized to delete—not other users' or system files.
- Require explicit confirmation for destructive operations, showing the affected files before deletion.
- Keep client access and requested capabilities narrowly scoped; never expose bearer tokens to MCP clients.
