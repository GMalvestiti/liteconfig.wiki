Constraint annotations define which values a field accepts. Lite Config checks them on load and on
every update. The same rules are also available through `ConfigHolder#metadata()`.

```java
@Config(name = "mymod")
public final class MyModConfig {

    @Entry(comment = "Scale of the HUD overlay.")
    @Range(min = 1, max = 8)
    public int hudScale = 2;

    @Pattern("[a-z0-9_]+")
    @Length(max = 16)
    public String profileName = "default";

    @AllowedValues({"mysql", "sqlite"})
    public String database = "sqlite";

    @Length(min = 1, max = 4)
    public List<String> enabledFeatures = new ArrayList<>(List.of("hud"));

    @NotNull
    public Path exportPath = Path.of("exports");

    @NotBlank
    public String displayName = "Player";

    public RenderMode mode = RenderMode.BALANCED;
}
```

## Supported constraints

**`@Range(min, max)`** limits a numeric field. Both ends are optional, and the bounds are
inclusive.

**`@Pattern(regex)`** requires a string field to match the expression in full.

**`@Length(min, max)`** limits the size of a string, collection, map, or array.

**`@AllowedValues({...})`** limits a string field to a fixed set of accepted values. Matching is
case-insensitive, so `"MySQL"` still matches `{"mysql", "sqlite"}`.

**`@NotNull`** requires any reference field to have a value.

**`@NotBlank`** requires a `String` field to be non-null and contain at least one non-whitespace
character.

Enum fields already have a fixed set of values, so they do not need an extra annotation. Their
constants still appear in metadata as allowed values.

## What gets rejected

A constraint must fit the field type:

- `@Range` for numeric fields.
- `@Pattern` for `String`.
- `@Length` for strings, collections, maps, and arrays.
- `@AllowedValues` for `String`.
- `@NotNull` for reference fields.
- `@NotBlank` for `String`.

Invalid declarations are config-model errors, not runtime data errors. Lite Config reports them as
`INVALID_CONSTRAINT` when the holder is built. That includes:

- A constraint on the wrong type.
- A `@Range` bound using `NaN`.
- `min` greater than `max`.
- A blank or invalid regular expression.
- `@AllowedValues({})`.
- Duplicate `@AllowedValues` entries that differ only by case.

## What enforcement looks like

When a value breaks a declared rule, the update is rejected and the current state stays in
place:

```java
UpdateResult result = holder.update(config -> config.hudScale = 12);
result.accepted();                       // false
result.violations().getFirst().id();    // "range.hudScale"
```

For a fixed set of values:

```java
UpdateResult result = holder.update(config -> config.database = "postgres");
result.accepted();                       // false
result.violations().getFirst().id();    // "value.database"
```

Violation ids follow the rule name and the persisted field path:

- `range.hudScale`
- `pattern.profileName`
- `length.enabledFeatures`
- `value.database`
- `value.mode`
- `notnull.exportPath`
- `notblank.displayName`

Nested fields use their full persisted path, such as `range.section.max_depth`.

Constraints run before `validate(...)`, so custom validation hooks only see values that already pass
the declared rules.

## File comments

Declared comments come only from `@Config(comment = ...)` and `@Entry(comment = ...)`. Defaults,
constraints, restart rules, and migration versions stay in metadata and validation results, but are
not turned into file comments automatically.

## Reading constraints from metadata

```java
ConfigMetadata metadata = holder.metadata();

ConfigProperty database = metadata.property("database").orElseThrow();
database.constraints().allowedValues();  // ["mysql", "sqlite"]

ConfigProperty hudScale = metadata.property("hudScale").orElseThrow();
hudScale.defaultValue();                 // 2
hudScale.constraints().max();            // OptionalDouble[8.0]

metadata.flatten().forEach(property ->
    System.out.println(property.path() + " -> " + property.type().getSimpleName()));
```

`property(path)` uses the same dotted path as the file. `flatten()` walks the full tree, including
nested objects. `properties()` stays at the current level so a tool can descend through `children()`
manually.

This metadata is descriptive only. It does not change live config state.
