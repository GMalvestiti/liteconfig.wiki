Lifecycle listeners react to completed holder operations.

Register them on the builder:

```java
ConfigHolder<MyModConfig> holder = LiteConfig.holder(MyModConfig.class)
    .modId("mymod")
    .onUpdate(ConfigSide.CLIENT, config -> hudRenderer.setScale(config.hudScale))
    .onLoad(ConfigSide.SERVER, config -> LOGGER.info("config loaded from disk"))
    .onSave(ConfigSide.SERVER, config -> LOGGER.debug("config saved"))
    .create();
```

Or add them later on the holder:

```java
ConfigSubscription subscription =
    holder.onUpdate(ConfigSide.CLIENT, config -> myAddon.onConfigChanged(config));

subscription.close();
```

Use `ConfigSide.CLIENT`, `SERVER`, or `BOTH`. If the chosen side has no active main-thread
executor, Lite Config skips the listener and logs the condition.

## When each listener runs

| Hook | Runs after |
|---|---|
| `onUpdate` | an accepted `update`, `updateAndSave`, or changed sync transition |
| `onLoad` | a successful `load` |
| `onSave` | a successful `save` or `updateAndSave` |

Listeners do not run for:

- Rejected updates.
- Unchanged synced values.
- A load that fell back to defaults.
- The internal load done by `create()`.

## Listener contract

The listener receives the published state, which is the same object returned by `data()`. Read it as
shared state. If you need to keep values after the callback returns, use `copy()`.

Listeners run on the selected side's main-thread executor in registration order.

If a listener throws, Lite Config logs `ConfigError.CHANGE_LISTENER_FAILED`. The original operation
still succeeds, and later listeners still run.

Use config-level hooks for normalization and validation inside the model. See
[[Validation and Lifecycle Hooks]].
