Implement `ConfigExtension` when the config class itself needs to participate in load, save, or
validation.

```java
@Config(name = "mymod")
public final class MyModConfig implements ConfigExtension {

    public int hudScale = 2;
    public String worldPreset = "default";

    @Override
    public void afterLoad() {
        hudScale = Math.max(1, Math.min(8, hudScale));
    }

    @Override
    public void beforeSave() {
        // optional normalization before writing
    }

    @Override
    public void validate(List<Violation> violations) {
        if (hudScale < 1 || hudScale > 8) {
            violations.add(Violation.of("hud-scale.range", "hudScale must be between 1 and 8, was " + hudScale));
        }
    }
}
```

## Hook order

- `afterLoad()` runs after deserialization and before validation.
- `validate(...)` runs during holder creation, after each load, and before each update is published.
- `beforeSave()` runs on a private copy immediately before serialization.

## When to use hooks

Use hooks for rules that depend on more than one field or need model-specific normalization.

Examples:

- Clamp or normalize older on-disk values in `afterLoad()`.
- Check that `minimum <= maximum` in `validate(...)`.
- Sort a list before saving in `beforeSave()`.

For simple bounds and fixed sets, prefer annotations such as `@Range`, `@Pattern`, `@Length`, and
`@AllowedValues`. Those run before `validate(...)` and already appear in metadata. See
[[Constraints and Metadata]].

## Validation failures

With `updateFailurePolicy = FALLBACK`, rejected updates come back on `UpdateResult`:

```java
UpdateResult result = holder.updateAndSave(config -> config.hudScale = 99);
if (!result.accepted()) {
    result.violations().forEach(v -> LOGGER.warn("{}: {}", v.id(), v.message()));
}
```

With `STRICT`, the same violations are available from `LiteConfigException.violations()`.

## Invalid values on load

If the file on disk loads successfully but fails validation, behavior follows
`@Config.readFailurePolicy`:

- `FALLBACK` backs up the file and restores defaults.
- `STRICT` throws.

These hooks belong to the config model itself. If you want to react after a holder finishes a load,
update, or save, use [[Lifecycle Listeners]] instead.
