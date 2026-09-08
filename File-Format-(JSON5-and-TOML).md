The format is declared on `@Config` since it changes the file on disk and its extension:

```java
@Config(name = "mymod")                              // config/mymod.json5
@Config(name = "mymod", format = ConfigFormat.TOML) // config/mymod.toml
```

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

TOML has no `null` literal. If a field is `null`, Lite Config omits it from the TOML file, and the
next load falls back to the field's declared default.

JSON5 can persist `null` directly.

If `null` is a meaningful long-term value in your config model, JSON5 is usually the safer choice.

## Changing formats later

Changing `format` changes the file extension. Lite Config does not migrate data from the old file to
the new one automatically.

That means:

1. The previous file is no longer read.
2. A new file is created in the new format.
3. Defaults are written unless you migrate the data yourself.

Pick the format early if you can.
