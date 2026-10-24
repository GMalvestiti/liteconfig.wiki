Each operation family has its own config-wide `FailurePolicy`. You declare them on `@Config`, and
every holder for that config follows the same behavior.

```java
@Config(
    name = "mymod",
    readFailurePolicy = FailurePolicy.FALLBACK,
    writeFailurePolicy = FailurePolicy.STRICT,
    updateFailurePolicy = FailurePolicy.FALLBACK
)
public final class MyModConfig {
}
```

| Policy | Behavior |
|--------|----------|
| `FALLBACK` | Log the failure and keep running when recovery is defined |
| `STRICT` | Throw `LiteConfigException` |

## What fallback covers

`FALLBACK` is for expected runtime failures such as:

- A corrupt file or a candidate that fails validation.
- A change refused because the config is inactive or controlled by a server.
- A load/update refused by a registration declared with `@Config(readOnly = true, name = "...")`.

It does not hide programming errors. These still propagate regardless of policy:

- Invalid config declarations.
- A `null` mutator.
- A validator or hook that throws unexpectedly.

That keeps deployment failures recoverable without hiding mistakes in the config model or API use.

## Handling exceptions

Every `LiteConfigException` includes a `ConfigError` code:

```java
try {
    holder.load();
} catch (LiteConfigException ex) {
    if (ex.error() == ConfigError.IO_LOAD_FAILURE) {
        // file is missing or unreadable
    }
}
```

Branch on `ex.error()`, not on the message text.

## Read fallback behavior

When `readFailurePolicy = FALLBACK` handles a corrupt or invalid file:

1. Lite Config renames the bad file to `<filename>.corrupt-<timestamp>`.
2. Defaults become the published state.
3. During active local `create()`, those defaults are written back immediately.
4. During a later `load()`, the defaults stay in memory until the next save.

That gives the player a working config again while preserving the original file for recovery.
An unbound WORLD holder uses defaults until a world opens. Invalid server settings are not treated
as a bad local file; sync fails with `SYNC_FAILED`.

Restart-sync behavior is separate from failure policies; see [[Synchronization]].
