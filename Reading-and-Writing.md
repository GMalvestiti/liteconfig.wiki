Use `data()` when you want the current published state, and `copy()` when you need a private deep
copy that you can keep or modify safely.

```java
MyModConfig shared = holder.data();   // shared published state, read only
MyModConfig mine = holder.copy();     // private deep copy
```

`data()` returns the current shared config. It is safe to read from any thread, but do not change
the returned object or anything inside it, otherwise such changes can be lost. Use the update methods to make changes.
This remains true after `close()`: `data()` keeps returning the last published snapshot and does
not check the holder's closed state. Other guarded operations still report that the holder is
closed. See [[Holder Lifecycle]] for details.

Use `copy()` when:

- You need a separate copy to edit.
- You want to compare old and new values.
- You want to prepare a candidate locally before applying part of it.

## Updating values

```java
holder.update(config -> config.showHints = false);   // publish in memory only
holder.updateAndSave(config -> config.hudScale = 3); // publish and save
```

The mutator receives a private candidate copy, not the live state. Lite Config validates that copy
before publishing it. If validation fails, the published state is unchanged.

```java
UpdateResult result = holder.updateAndSave(config -> config.hudScale = 99);
if (!result.accepted()) {
    result.violations().forEach(v -> LOGGER.warn("{}: {}", v.id(), v.message()));
}
```

A mutator that throws is treated as a programming error and propagates.

## Ownership and availability

```java
ConfigType owner = holder.type();
boolean active = holder.isActive();
Optional<Path> file = holder.path();
Optional<MyModConfig> desired = holder.pending();
```

`type()` reports CLIENT, WORLD, or SERVER ownership. `isActive()` reports whether settings are
available locally or from a server; it does not mean the holder accepts local changes. `path()`
returns the active local config file, if there is one.

An unbound WORLD holder is inactive and has no local file. See [[Names and Paths]] for ownership
availability and [[Synchronization]] for server-controlled values.

`@Config(name = "...", readOnly = true)` refuses explicit loads and updates through every holder
but still allows saving **active local** state. The default is `false`. This registration-wide rule
cannot be bypassed by another builder; initialization loads and remote sync remain allowed.
Inactivity or remote authority still prevents saving.

## Pending restart values

`pending()` returns an isolated copy of the full desired config while restart-only changes are
waiting to take effect. It is empty otherwise. The snapshot includes ordinary fields too; those
values are already active and reflect their latest updates. Use `data()` to read the active config.

```java
holder.pending().ifPresent(desired ->
    LOGGER.info("Renderer requested for next restart: {}", desired.renderer));
```

Changing the returned copy does not change the holder. Local restart-only changes for all three
config types appear in `pending()`. See [[Field Entries]] for when they take effect and how to save
them; [[Synchronization]] covers remotely received settings.

## Synchronous operations

`load()`, `save()`, `update(...)`, and `updateAndSave(...)` run synchronously on the caller, including
validation, hooks, field listeners, lifecycle events, and persistence. Failures are handled by the
configured policies.

If your mutator or event needs game-thread code, schedule explicitly:

```java
client.execute(() -> holder.updateAndSave(config -> config.hudScale = 3));
server.execute(() -> holder.load());
```

Repeated `create()` calls for the same config and owner share one holder. See [[Holder Lifecycle]]
for closing holders and subscriptions.
