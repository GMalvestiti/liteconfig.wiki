The format is declared on `@Config` since it changes the file on disk and its extension:

```java
@Config(name = "mymod")                             // config\mymod\mymod.json5
@Config(name = "mymod", format = ConfigFormat.TOML) // config\mymod\mymod.toml
```

These paths assume `.modId("mymod")` and the default SERVER ownership and mod-ID scoping.
Set `modIdDirectory = false` to retain the unscoped layout or any other custom path.
WORLD uses the current world's `liteconfig` root instead. See [[Names and Paths]].

The Java model, annotations, and holder API stay the same. Only the file representation changes.

## JSON5

JSON5 is the default.

```json5
// Settings for MyMod.
{
  // Scale of the HUD overlay.
  "hudScale": 3,
  "showHints": true
}
```

JSON5 is useful when you want a file that is close to JSON but easier to edit by hand. Lite Config
accepts comments, trailing commas, and unquoted keys where JSON5 allows them.

When Lite Config saves the file, it regenerates the comments declared by `@Config` and `@Entry`. It
does not preserve extra comments a user added by hand.

## TOML

```toml
# Settings for MyMod.

# Scale of the HUD overlay.
hudScale = 3
showHints = true
```

TOML is useful when your users already expect a TOML-style config file.

## Null handling

TOML has no `null` literal. Saving a config that contains a `null` field or a `null` array element
fails with a save error instead of silently dropping the value, so the existing file is left
unchanged.

JSON5 can persist `null` directly.

If `null` is a meaningful value in your config model, use JSON5.

## Built-in Java values

Primitives, wrappers, enums, typed arrays (including primitive and multidimensional arrays), lists,
sets, and maps can be persisted and deep-copied. `UUID`, `BigInteger`, `BigDecimal`, `Duration`,
`Instant`, `LocalDate`, `LocalTime`, and `LocalDateTime` use lossless, locale-independent strings in
both formats. Big integer/decimal fields also accept numeric input for compatibility, but saves use
strings to avoid TOML and JSON number precision limits. TOML integers must fit in a 64-bit `long`;
larger values fail to save instead of being truncated.

Nested user-defined objects remain ordinary sections. Arbitrary Java-library objects and
`Optional` are not automatically serialized through their internal fields; register a codec for
custom value types.

## Changing formats later

Changing `format` changes the file extension. Lite Config does not migrate data from the old file to
the new one automatically.

That means:

1. The previous file is no longer read.
2. A new file is created in the new format when the owner is active and local.
3. Defaults are written unless you migrate the data yourself.

Pick the format early if you can.
