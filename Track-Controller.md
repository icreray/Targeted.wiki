# Track Controllers

A **Track Controller** determines the target progress of a [track](Custom-Modes#mode). It updates the track
based on the current targeting context, allowing animations to respond to changes in the game.

Each track must have a controller, specified by the `controller` field in its [definition](Custom-Modes#-mode).


## 🏷️ Controller types

Targeted provides two types of track controllers:

- **Simple controllers** — predefined controllers that can be referenced directly by their identifier.
- **Typed controllers** — controllers that require additional configuration.


## ✨  Simple controllers

A simple controller is specified using its resource identifier:

```json
{
  "id": "transition",
  "duration": 3,
  "controller": "targeted:transition_progress"
}
```

Targeted includes the following built-in simple controllers:

| Controller | Description |
|---|---|
| [`targeted:transition_progress`](#targetedtransition_progress) | Controls the track's progress when the mode is enabled or disabled. |
| [`targeted:health_percent`](#targetedhealth_percent) | Sets the track's progress according to the targeted living entity's health percentage. |

#### `targeted:transition_progress`

This controller animates a track when its mode becomes active or inactive.

- When the mode is enabled, the track progresses from `0` to `1`.
- When the mode is disabled, the track progresses from its current value back to `0`.

This is useful for animations that should play when a crosshair mode appears or disappears.

#### `targeted:health_percent`

This controller sets the track's target progress to the targeted living entity's health percentage.

For example, an entity with 75% health will cause the track to move towards `0.75`.

This is useful for health indicators and other animations that represent an entity's health.

## ⚙️ Typed controllers

Unlike simple controllers, typed controllers require an object containing a `type` field and any additional configuration fields.

#### `targeted:block_property`

This controller sets the track's progress according to the value of a block state property.

It requires two fields:

| Field | Description |
|---|---|
| `block` | The identifier of the block to check. |
| `property` | The name of the block state property to read. |

The property value is converted into normalized progress based on its position among the property's possible values.

**Example:**

```json
{
  "id": "block_state",
  "duration": 5,
  "controller": {
    "type": "targeted:block_property",
    "block": "minecraft:oak_log",
    "property": "axis"
  }
}
```

In this example, the track's progress is determined by the `axis` property of the targeted oak log.

The controller only updates the track when the targeted block matches the configured block.

## Track progress

A controller determines the track's target progress, but the track itself handles the transition towards that value.

Track progress is normalized, ranging from `0` to `1`, and is affected by the track's `duration`.

Animations use this progress value to determine which sprite to display.