`@Config` declares ownership as well as a file name:

- `type` is `ConfigType.CLIENT`, `WORLD`, or `SERVER`; the default is `SERVER`.
- `name` is the file name.
- `path` is a relative directory within the owner's root; the default is empty.
- `modIdDirectory` defaults to `true`, adding the builder's mod ID before `path`.

## Ownership

| Type | Owner | File root and availability |
|---|---|---|
| `CLIENT` | Preferences saved by each player | Configured `baseDir`; unavailable on dedicated servers |
| `SERVER` | Settings saved by the server | Configured `baseDir`; clients also load their local copy |
| `WORLD` | Settings for the current world | `<world>\liteconfig`; defaults before a world opens |

```java
@Config(name = "preferences", type = ConfigType.CLIENT)
public final class PreferencesConfig {
    public boolean showHints = true;
}

@Config(name = "rules", type = ConfigType.WORLD)
public final class WorldRulesConfig {
    public int maxTeamSize = 4;
}
```

Holders can be created before Minecraft starts. WORLD settings load automatically when a world
loads and return to defaults when it closes. Before a world loads, a WORLD holder has no file and
cannot save local changes. CLIENT settings are available only in the physical client game, not on
a dedicated server.

Ownership does **NOT** enable sync. SERVER/WORLD values synchronize only when marked with
`@Config.sync` or `@Entry.sync`; CLIENT never synchronizes.

## Layout

For CLIENT and SERVER, `baseDir` defaults to the game's config directory, `config` by default.
The scoped layout is:

```text
<baseDir>\<modId>\<path>\<name>.<format extension>
```

WORLD authoritative files use:

```text
<world>\liteconfig\<modId>\<path>\<name>.<format extension>
```

`<world>` is the **world save root** (`LevelResource.ROOT`), shared by the overworld, Nether,
End, and custom dimensions.

With `.modId("mymod")` and the default mod-ID folder:

| Declaration | Resolved path |
|---|---|
| `@Config(name = "settings")` | `config\mymod\settings.json5` |
| `@Config(name = "client", type = ConfigType.CLIENT)` | `config\mymod\client.json5` |
| `@Config(name = "hud", path = "gui")` | `config\mymod\gui\hud.json5` |
| `@Config(name = "settings", format = ConfigFormat.TOML)` | `config\mymod\settings.toml` |
| `@Config(name = "rules", type = ConfigType.WORLD)` | `<world>\liteconfig\mymod\rules.json5` |
| `@Config(name = "rules", type = ConfigType.WORLD, modIdDirectory = false)` | `<world>\liteconfig\rules.json5` |

Missing directories are created only for active local persistence.

## Existing unscoped files

Set `modIdDirectory = false` to retain the previous layout:

```java
@Config(name = "mymod", modIdDirectory = false) // config\mymod.json5
@Config(name = "hud", path = "mymod/gui", modIdDirectory = false)
// config\mymod\gui\hud.json5
```

This removes only the automatic mod-ID directory; WORLD still uses the world's `liteconfig` folder.
With unscoped generic names, take care to avoid collisions with other mods.

`holder.type()` reports ownership. `holder.isActive()` is true when local settings are available or
server settings are active. `holder.path()` returns the active local file when there is one; an
unbound WORLD holder has no path.

## Rules for `name`

`name`:

- Must not be blank.
- Must not contain `/` or `\`.
- Must not be just the format extension.

If the format extension is missing, Lite Config appends it. If it is already present, it is left as
is, case-insensitively.

## Rules for `path`

`path`:

- Must be relative.
- Uses `/` as separator inside the annotation value.
- Must stay inside the resolved owner root and mod-ID scope, when enabled, after normalization.

Absolute paths and `..` escapes are rejected with `ConfigError.INVALID_CONFIG_PATH`.

Two declarations that resolve to the same absolute path fail with
`ConfigError.CONFLICTING_CONFIG_PATH`.

## Custom base directories

Override `baseDir(...)` on the builder when you want a different config folder for CLIENT or
SERVER:

```java
LiteConfig.holder(MyModConfig.class)
    .modId("mymod")
    .baseDir(Path.of("custom-config"))
    .create();
```

With scoping enabled, this resolves `custom-config\mymod\<path>\<name>.json5`. WORLD files always
go under `<world>\liteconfig`; changing `baseDir` does not redirect them.
