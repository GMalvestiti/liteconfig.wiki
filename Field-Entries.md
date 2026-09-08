`@Entry` controls how one field appears in the file and how Lite Config treats it at runtime.
`@Config(comment = ...)` does the same for the file header comment.

```java
@Config(name = "mymod", comment = "Settings for MyMod.")
public final class MyModConfig {

    @Entry(name = "hud_scale", comment = "Scale of the HUD overlay, 1 to 4.")
    public int hudScale = 2;

    @Entry(restart = true, comment = "Takes effect on the next launch.")
    public String worldPreset = "default";

    @Entry(comment = {"Enable the particle overlay.", "Disable on low-end hardware."})
    public boolean particleOverlay = true;
}
```

## Entry options

**`name`** changes the persisted key without changing the Java field name. Use it when you want
`snake_case` on disk, need to keep an old key after a Java rename, or need a key that is not a
legal Java identifier.

**`comment`** writes text above the entry. One array item becomes one line. An empty string becomes a
blank comment line. If a string contains newlines, Lite Config splits it into multiple comment
lines.

```java
@Entry(comment = "Single line.")
@Entry(comment = {"Line one.", "Line two."})
```

The file format decides how comments are rendered:

- JSON5 uses `//` for one line or `/* ... */` for multiple lines.
- TOML uses one `#` line per comment line.

**`restart`** marks a field that only takes effect after restart. A runtime update that changes such
a field is rejected as a unit:

```java
UpdateResult result = holder.update(config -> config.worldPreset = "flat");
result.accepted();                       // false
result.violations().getFirst().id();    // "restart.worldPreset"
```

The restart check follows nested config objects, but it does not descend into collections or maps.

**`translationKey`** stores the label key for config screens and other integrations. Lite Config
exposes the key through metadata and leaves resolution to your translation system.

**`sync`** sends that field from the server to connected clients. Use it for server-owned values
that clients need to read. Marking a nested object syncs its persisted leaves. See
[[Synchronization]].

**`callback`** names a method on the declaring object that runs after Lite Config publishes a real
change:

```java
@Entry(callback = "applyHudScale")
public int hudScale = 2;

private void applyHudScale(Integer oldValue, Integer newValue, boolean fromSync) {
    hudRenderer.setScale(newValue);
}
```

The signature must be:

```java
void method(BoxedFieldType oldValue, BoxedFieldType newValue, boolean fromSync)
```

Primitive fields use boxed types such as `Integer`. Inherited and private methods work. Lite Config
checks the callback while building the holder and reports
`INVALID_ENTRY_ON_SET_CALLBACK` for a bad declaration.

Callbacks run only after an accepted change that actually changed the value. They do not run for a
rejected update or a no-op update. The new state is already published when the callback runs, so use
callbacks for side effects such as refreshing cached UI or reconfiguring a renderer.

## Ignoring a field

`@Ignore` removes a field from persistence completely.

```java
@Config(name = "mymod")
public final class MyModConfig {

    public int hudScale = 2;

    @Ignore
    public String sessionCache = "";
}
```

Ignored fields are not written, not loaded, not validated, not commented, and not checked by the
restart guard. Use `@Ignore` when a field must stay on the class but does not belong in the config
file.

## Nested sections

Lite Config persists every non-static, non-transient field unless it has `@Ignore`. Persisted fields
cannot be `final`, because loading replaces their values.

A plain object becomes a nested section:

```java
@Config(name = "mymod")
public final class MyModConfig {
    public Hud hud = new Hud();

    public static final class Hud {
        public int scale = 2;
        public boolean compact = false;
    }
}
```

Use a `static` nested class with a no-argument constructor. A class annotated with `@Config` is a
file root and cannot also be nested inside another `@Config` root. Arrays, enums, lists, sets,
maps, and values with registered codecs are stored as leaf values instead of nested sections.
