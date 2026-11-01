Lite Config is a JSON5/TOML configuration library for Minecraft mods on Fabric and NeoForge. Annotate any Java class with @Config and pass it to a builder to get a ConfigHolder that automatically manages file resolution, safe I/O, lifecycle events, sync, and more.

**Features:**
* **Files:** Read and write JSON5 or TOML, with defaults and recovery from damaged files.
* **Updates:** Validate changes and provide copies when you need to edit config data.
* **Flexible reads:** Read the current config from any thread.
* **Ownership:** Choose client/server settings or world-owned settings.
* **Opt-In Network Sync:** Automatically synchronizes marked configs or individual fields from server to client.
* **Restart settings:** CLIENT changes wait for game startup; WORLD changes apply when that world loads again; SERVER restart settings take effect after a game restart.
* **Custom Update API:** `update` and `updateAndSave` return an `UpdateResult` with acceptance status and validation violations.
* **Failure Policies:** Granular control over read, write, and update errors, from graceful fallbacks to strict exceptions.
* **Lifecycle Events and Hooks:** Synchronous load, save, and update events, plus config-level normalization and validation hooks.
* **Declared constraints:** Enforces numeric bounds, string patterns, and collection sizes, and more via annotations on load/update.
* **Runtime Metadata:** Access every field's path, type, default, comment, translation key, and constraints at runtime.
* **Version Migrations:** Uses stamped file revisions to upgrade older configs step-by-step without losing player data.
* **Persistence Control:** Fully customize file paths, field names, automated comments, and ignored fields.

**Outside Lite Config's Scope (yet):**
* **Config Screen:** Lite Config is a data-layer solution and doesn't render config screens by itself, allowing you to pair it with any UI library or custom screens.
