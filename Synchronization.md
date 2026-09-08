Synchronization sends selected config values from server to client.

```java
@Config(name = "rules", sync = true)
public final class RulesConfig {
    public int maxTeamSize = 4;
    public boolean friendlyFire = false;
}
```

With `sync = true` on the config, every persisted leaf in that config becomes server-owned.

## Choosing what to sync

Use config-level sync when the full file belongs to the server. For mixed configs, sync only the
fields clients need:

```java
@Config(name = "rules")
public final class RulesConfig {
    @Entry(sync = true)
    public int maxTeamSize = 4;

    public String localLogPath = "logs/audit";
}
```

Nested objects follow the same rule:

- Syncing a config syncs all persisted leaves under it.
- Syncing a nested object syncs its persisted leaves.
- Syncing one leaf syncs only that leaf.

You can inspect synced properties through `holder.metadata().synced()`.

## Join flow and updates

Sync is one-way and server-authoritative.

When a client joins:

1. The server sends a cached hash for each synced config it has loaded.
2. The client requests only the configs whose hash does not match.
3. The server replies with its current synced values.
4. The client applies those values and writes them to disk on the config worker.

Later accepted server loads and updates are broadcast again. If the synced content did not change,
Lite Config skips the packet.

Values that are not synced stay local on the client.

## Restart-only synced values

If a synced field is marked `restart = true` and the server changes it, Lite Config writes the new
value to the client file but keeps the old in-memory value. The client is then disconnected with a
restart message. After restart, the file loads the server value and the hashes match.

## Custom synced types

Built-in synced leaf types include primitive values, strings, characters, enums, `List<T>`,
`Set<T>`, and `Map<K, V>`. A custom leaf type needs a registered stream codec before a synced holder
using that type is created.

Use Minecraft codecs when you already have them:

```java
public record IntRange(int minimum, int maximum) {

    public static final Codec<IntRange> CODEC = RecordCodecBuilder.create(instance -> instance.group(
        Codec.INT.fieldOf("minimum").forGetter(IntRange::minimum),
        Codec.INT.fieldOf("maximum").forGetter(IntRange::maximum)
    ).apply(instance, IntRange::new));

    public static final StreamCodec<ByteBuf, IntRange> STREAM_CODEC = StreamCodec.composite(
        ByteBufCodecs.VAR_INT, IntRange::minimum,
        ByteBufCodecs.VAR_INT, IntRange::maximum,
        IntRange::new
    );
}

LiteConfig.codecs()
    .registerCodec(IntRange.class, IntRange.CODEC)
    .registerStreamCodec(IntRange.class, IntRange.STREAM_CODEC);
```

`Codec<T>` is used for file persistence and deep copying. `StreamCodec<ByteBuf, T>` is used for
network sync.

## Packet behavior

Lite Config batches synced entries by count.

| Limit | Maximum |
|---|---|
| Entries per packet | 64 |

Large responses are split into ordered chunks. Restart handling for one response finishes after the
last chunk is applied.

## Compatibility

Each synced payload includes a schema fingerprint based on synced paths, order, and wire types.
Clients request the server value again when that shape differs.

Clients that do not support the optional payload are simply not sent it and can still connect.
