# SnowLogger API Reference

The `SnowLogger` constructor creates a named structured logger.

## Constructor

```gml
new SnowLogger(name);
```

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | String | `""` | Name attached to logs created by the logger. |

### Example

```gml
player_logger = new SnowLogger("Player");
player_logger.info("Player spawned");
```

## Properties

## `create_named`

```gml
logger.create_named(name);
```

Creates and returns an independent named logger.

When called from an existing named logger, the new name is appended to the existing name using the configured delimiter.

### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | String | Name of the new logger. |

### Returns

`SnowLogger`

### Example

```gml
player_logger = new SnowLogger("Player");
stats_logger = player_logger.create_named("Stats");

stats_logger.info("Player level increased");
```

With the default delimiter, the log name is `Player.Stats`.

## Logging methods

All logging methods accept a message and optional structured data.

### Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | String | Required | Human-readable log message. |
| `data` | Any | `undefined` | Optional data included with the log. |

The supplied data must be compatible with `json_stringify()`.

## `debug`

```gml
logger.debug(message, data);
```

Emits a debug-level log.

```gml
player_logger.debug("Recalculating player stats", {
    active_modifiers: 4,
});
```

## `info`

```gml
logger.info(message, data);
```

Emits an informational log.

```gml
player_logger.info("Player entered a new area", {
    area: "Whispering Forest",
});
```

## `warning`

```gml
logger.warning(message, data);
```

Emits a warning-level log.

```gml
player_logger.warning("Player health is low", {
    health: 15,
    max_health: 100,
});
```

## `warn`

```gml
logger.warn(message, data);
```

Alias of `warning()`.

```gml
player_logger.warn("Player health is low");
```

## `error`

```gml
logger.error(message, data);
```

Emits an error-level log.

```gml
player_logger.error("Player action failed", {
    action: "attack",
    reason: "on cooldown",
});
```

## `fatal`

```gml
logger.fatal(message, data);
```

Emits a fatal-level log.

```gml
player_logger.fatal("Player state could not be restored", {
    checkpoint: 3,
    reason: "saved state is invalid",
});
```