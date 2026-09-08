`@Config.name()` and `@Config.path()` do different jobs:

- `name` is the file name.
- `path` is the directory under the base config directory.

They combine like this:

```text
<baseDir>/<path>/<name>.<format extension>
```

`baseDir` defaults to the platform config directory, usually `config/`. `path` defaults to an empty
string.

| Declaration | Resolved path |
|---|---|
| `@Config(name = "mymod")` | `config/mymod.json5` |
| `@Config(name = "client", path = "mymod")` | `config/mymod/client.json5` |
| `@Config(name = "hud", path = "mymod/gui")` | `config/mymod/gui/hud.json5` |
| `@Config(name = "mymod", format = TOML)` | `config/mymod.toml` |

Missing directories are created on first save.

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
- Must stay inside `baseDir` after normalization.

Absolute paths and `..` escapes are rejected with `ConfigError.INVALID_CONFIG_PATH`.

## Naming advice

Lite Config does not automatically prefix files with the mod id. If you use generic names in the
shared root, they can collide with other mods.

```java
@Config(name = "mymod")             // config/mymod.json5
@Config(name = "client", path = "mymod")
@Config(name = "server", path = "mymod")
```

Avoid this:

```java
@Config(name = "client")            // config/client.json5
```

Two config types that resolve to the same absolute path fail with
`ConfigError.CONFLICTING_CONFIG_PATH`.

## Custom base directories

Override `baseDir(...)` on the builder when you want a different root, such as per-world data or a
temporary directory in tests:

```java
LiteConfig.holder(MyModConfig.class)
    .modId("mymod")
    .baseDir(FabricLoader.getInstance().getConfigDir().resolve("mymod"))
    .create();
```

Providing `baseDir(...)` also lets plain unit tests use holders without asking the loader for the
platform config directory.
