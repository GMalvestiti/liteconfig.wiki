Use `data()` when you want the current published state, and `copy()` when you need a private deep
copy that you can keep or modify safely.

```java
MyModConfig shared = holder.data();   // shared published state, read only
MyModConfig mine = holder.copy();     // private deep copy
```

`data()` is cheap and is the usual choice for reads on game logic paths. Do not mutate the returned
object. It is shared with other readers.

Use `copy()` when:

- You need several fields from one stable snapshot.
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

## Async operations

Every holder also provides async methods backed by the shared config worker:

```java
holder.saveAsync();
holder.updateAndSaveAsync(config -> config.hudScale = 3).thenAccept(result -> { /* ... */ });
```

All lifecycle operations for one config are serialized on that config's worker lane. Synchronous
methods wait for completion. Async methods return a `CompletableFuture`.

Do not start another config operation from inside a mutator or lifecycle hook. Lite Config rejects
that as `NESTED_CONFIG_OPERATION`. Chain follow-up work after the current call or future finishes.
