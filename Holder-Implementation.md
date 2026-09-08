Every holder uses the same `ConfigHolder` API. You choose mutable or read-only behavior when
building it, then choose sync or async methods per operation.

| Builder call | Behavior | Typical use |
|---|---|---|
| `create()` | allows load and update operations | normal runtime config |
| `readOnly().create()` | refuses load and update operations | config this code only reads |

```java
ConfigHolder<MyModConfig> config = LiteConfig.holder(MyModConfig.class)
    .modId("mymod")
    .create();

config.update(values -> values.hudScale = 3);
config.saveAsync();

ConfigHolder<MyModConfig> readOnly = LiteConfig.holder(MyModConfig.class)
    .modId("mymod")
    .readOnly()
    .create();
```

## Worker model

Each config runs its lifecycle work on one worker lane. `load`, `save`, `update`, and
`updateAndSave` wait for completion. The async variants return `CompletableFuture`.

Starting a new config operation from inside a mutator or lifecycle hook is rejected as
`NESTED_CONFIG_OPERATION`. Queue follow-up work after the current call or future finishes.

## Read-only behavior

A read-only holder still exposes `data()`, `copy()`, `metadata()`, and `save()`.

It refuses `load()` and update operations through the configured failure policy:

- Under `STRICT`, the call throws.
- Under `FALLBACK`, `load()` logs and skips the operation, and updates return a rejected result.

The underlying config is still shared. If another mutable holder changes the state, this holder sees
that change through `data()`.

## One registration per config path

Lite Config registers one shared backing state per config path. Building a second holder for the
same config does not create a second copy of the state.

```java
ConfigHolder<MyModConfig> hud = LiteConfig.holder(MyModConfig.class).modId("mymod").create();
ConfigHolder<MyModConfig> commands = LiteConfig.holder(MyModConfig.class).modId("mymod").create();

hud.updateAndSave(config -> config.hudScale = 3);

commands.data().hudScale; // 3
```

The first holder creation resolves the file and options. Later holders reuse the same registration.
Each holder can still add its own listeners.

## Closing a holder

Call `close()` when a holder is no longer needed.

Closing a holder:

- Removes listeners registered through that holder.
- Releases the shared registration after the last holder closes.
- Still leaves `data()` and `metadata()` readable on the closed handle.

Lifecycle and mutation operations are rejected after close.
