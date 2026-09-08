Lite Config is a JSON5/TOML configuration library for Minecraft mods on Fabric and NeoForge. Annotate any Java class with @Config and pass it to a builder to get a ConfigHolder that automatically manages file resolution, safe I/O, lifecycle events, sync, and more.

**Features:**
* **Data layer:** Handles JSON5/TOML formats, paths, default values, atomic writes, and automatic corruption recovery.
* **State Management:** Provides validated snapshots, deep copies, runtime updates, and custom state cloning.
* **Opt-In Network Sync:** Automatically synchronizes marked configs or individual fields from server to client.
* **Async and Read-only:** Offers synchronous, asynchronous, or read-only options to match your threading model.
* **Restart Guards:** Blocks runtime updates and defers synchronized changes for fields requiring a game restart.
* **Custom Update API:** `update` and `updateAndSave` return an `UpdateResult` with acceptance status and validation violations.
* **Failure Policies:** Granular control over read, write, and update errors, from graceful fallbacks to strict exceptions.
* **Lifecycle Hooks:** Event listeners for load, save, and update phases, plus config-level normalization and validation hooks.
* **Declared constraints:** Enforces numeric bounds, string patterns, and collection sizes, and more via annotations on load/update.
* **Runtime Metadata:** Access every field's path, type, default, comment, translation key, and constraints at runtime.
* **Version Migrations:** Uses stamped file revisions to upgrade older configs step-by-step without losing player data.
* **Persistence Control:** Fully customize file paths, field names, automated comments, and ignored fields.

**Outside Lite Config's Scope:**
* **Config Screen:** Lite Config is a data-layer solution and doesn't render config screens by itself, allowing you to pair it with any UI library or custom screens.