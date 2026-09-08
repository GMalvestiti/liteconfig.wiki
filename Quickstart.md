Start with one plain config class. Give each persisted field a default value and keep a no-argument
constructor available.

```java
@Config(name = "mymod") // JSON5 by default
public final class MyModConfig {
    public boolean showHints = true;
    public int hudScale = 2;
}
```

Use TOML by changing the annotation:

```java
@Config(name = "mymod", format = ConfigFormat.TOML)
public final class MyModConfig {
    public boolean showHints = true;
    public int hudScale = 2;
}
```

Create one holder during mod initialization and keep it for the life of the mod:

```java
public final class MyMod implements ModInitializer {

    public static final ConfigHolder<MyModConfig> CONFIG = LiteConfig.holder(MyModConfig.class)
        .modId("mymod")
        .create();
}
```

`create()` resolves the file path, validates the config model, loads an existing file if present,
or writes defaults if the file does not exist yet.

Read the current published state with `data()`:

```java
if (MyMod.CONFIG.data().showHints) {
    // ...
}
```

Apply runtime changes with `update(...)` or `updateAndSave(...)`:

```java
MyMod.CONFIG.update(config -> config.hudScale = 3);        // memory only
MyMod.CONFIG.updateAndSave(config -> config.hudScale = 4); // memory + disk
```

If a change is invalid, Lite Config rejects it and keeps the current state:

```java
UpdateResult result = MyMod.CONFIG.update(config -> config.hudScale = 99);
if (!result.accepted()) {
    result.violations().forEach(v -> LOGGER.warn("{}: {}", v.id(), v.message()));
}
```

The saved JSON5 file looks like this:

```json5
{
  "showHints": true,
  "hudScale": 4
}
```

Next pages:

1. [[Field Entries]] to control names, comments, restart rules, sync, and callbacks.
2. [[Constraints and Metadata]] to declare allowed values and read them back for tools or screens.
3. [[Reading and Writing]] to use copies, async operations, and updates safely.
