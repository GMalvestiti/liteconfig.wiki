# Holder lifetime

Repeated calls to `create()` for the same config and owner return the same holder. Updates and
subscriptions made through one reference are visible through every other reference.

```java
ConfigHolder<MyModConfig> hud = LiteConfig.holder(MyModConfig.class).identifier("mymod").create();
ConfigHolder<MyModConfig> commands = LiteConfig.holder(MyModConfig.class).identifier("mymod").create();

assert hud == commands; // aliases of the same holder
hud.updateAndSave(config -> config.hudScale = 3);

commands.data().hudScale; // 3
```

## Keeping the holder on its config

The config class can own its holder, including through a `static` block:

```java
@Config(name = "mymod")
public final class MyModConfig {

    public static final ConfigHolder<MyModConfig> HOLDER;

    static {
        HOLDER = LiteConfig.holder(MyModConfig.class).identifier("mymod").create();
    }

    public boolean showHints = true;
}
```

Both `MyModConfig.HOLDER` and an external `create()` work as the first access and return the same
holder for the same scope and directory.

## Closing a holder

Because references share one holder, `close()` through any reference closes it for all callers.
Close an individual `ConfigSubscription` when you only want to remove that event. Files are not
deleted. After close, guarded operations such as `copy()`, `metadata()`, and updates report that the
holder is closed, and new subscriptions are no-ops. `data()` is the exception: it remains a
lock-free read and returns the last published snapshot, so a reader that races with close does not
get a null-state failure. Treat that snapshot as read-only, as usual. A later `create()` starts a
new holder, while old references remain closed for all other operations.
