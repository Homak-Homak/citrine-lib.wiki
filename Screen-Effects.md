# Screen Effects

Citrine provides client-side screen effects for adding visual feedback to gameplay. These include screen flashes and screen shake, both of which support easing and can be triggered through server-side networking.

**Packages:**
- `org.carpentry.citrine.api.client.flash`
- `org.carpentry.citrine.api.client.shake`

## Screen Flash

The screen flash system overlays the player's HUD with either a solid color or a texture. The overlay gradually fades according to the selected `EasingType`.

### ScreenFlash

`ScreenFlash` is a record containing the data for an individual screen flash.

```java
public record ScreenFlash(
    float ticks,
    float startTime,
    Color color,
    Identifier img,
    EasingType type
) {}
```

| Field | Description |
|---|---|
| `ticks` | Duration of the flash, in ticks. |
| `startTime` | World time at which the flash started. |
| `color` | Color used for the overlay. |
| `img` | Texture used for the overlay. |
| `type` | Easing function controlling the fade. |

A flash uses either `color` or `img`, depending on the selected overload.

### ScreenFlashManager

`ScreenFlashManager` manages active screen flashes on the client.

#### `addFlash()`

Adds a new color-based or texture-based screen flash.

```java
ScreenFlashManager.addFlash(
    20,
    Color.WHITE,
    EasingType.QUAD
);
```

For a texture-based flash:

```java
ScreenFlashManager.addFlash(
    20,
    new Identifier("example", "textures/gui/flash.png"),
    EasingType.QUAD
);
```

Both overloads accept:

| Parameter | Description |
|---|---|
| `ticks` | Duration of the flash. |
| `color` / `img` | Color or texture to display. |
| `type` | Easing function used during the fade. |

The manager obtains the current world time and uses it as the flash's start time. If the client has no active world, the flash is ignored.

#### Other methods

| Method | Description |
|---|---|
| `getActiveFlashes()` | Returns the list of active flashes. |
| `removeFlash(ScreenFlash)` | Removes a specific flash. |
| `clearExpired(float currentTime)` | Removes flashes whose duration has elapsed. |

### ScreenFlashHudElement

`ScreenFlashHudElement` implements Fabric's `HudRenderCallback` and is responsible for rendering active flashes.

During HUD rendering, it:

1. Retrieves the current world time and tick delta.
2. Removes expired flashes.
3. Calculates each flash's elapsed time and progress.
4. Applies the selected easing function to determine opacity.
5. Draws the color or texture overlay across the screen.

The overlay's alpha is calculated as:

```java
float alpha = 1.0f - flash.type().getEased(progress);
```

The resulting alpha is applied to the HUD overlay.

**Important:** `ScreenFlashHudElement` must be registered as a HUD render callback by the client initialization code. The class itself does not register automatically.

## Networked Screen Flash

`NetworkedScreenFlashManager` allows the server to trigger screen flashes for individual players or collections of players.

### `sendFlash()`

There are two overloads for sending flashes.

**Color-based flash:**

```java
NetworkedScreenFlashManager.sendFlash(
    player,
    20,
    Color.WHITE,
    EasingType.QUAD
);
```

**Texture-based flash:**

```java
NetworkedScreenFlashManager.sendFlash(
    player,
    20,
    new Identifier("example", "textures/gui/flash.png"),
    EasingType.QUAD
);
```

Both methods accept a `ServerPlayerEntity`, duration, and easing type, with either a `Color` or an `Identifier`.

The manager sends the corresponding packet to the target player. The duration is converted to an integer before transmission.

### Multiple players

The manager also supports sending flashes to collections of players:

```java
NetworkedScreenFlashManager.sendFlash(
    world.getPlayers(),
    20,
    Color.RED,
    EasingType.QUAD
);
```

Players that are not `ServerPlayerEntity` instances are skipped.

## Screen Shake

The screen shake system produces randomized horizontal and vertical noise values that can be used to offset the player's camera.

Unlike screen flashes, screen shake is represented by individual `ScreenShakeInstance` objects managed by `ScreenShakeManager`.

### ScreenShakeInstance

Each `ScreenShakeInstance` represents one active screen shake.

```java
new ScreenShakeInstance(
    EasingType.QUAD,
    5.0f,
    20
);
```

| Parameter | Description |
|---|---|
| `easing` | Easing function controlling how the shake loses intensity. |
| `intensity` | Initial shake strength. |
| `durationTicks` | Duration of the shake, in ticks. |

The duration is clamped to a minimum of one tick.

#### `getStrength(float tickDelta)`

Returns the current shake strength, interpolated using the supplied tick delta.

The strength starts at the configured intensity and gradually decreases toward zero according to the selected easing function.

#### `tick()`

Advances the instance's age by one tick.

Returns `true` when the instance has reached its duration and should be removed.

### ScreenShakeManager

`ScreenShakeManager` manages all active screen shake instances.

#### `add()`

Adds a new shake instance:

```java
ScreenShakeManager.add(
    new ScreenShakeInstance(
        EasingType.QUAD,
        5.0f,
        20
    )
);
```

Multiple instances can be active simultaneously.

#### `tick()`

Advances the manager's shake state.

This method:
- Updates the previous and current noise values.
- Generates new randomized horizontal and vertical noise.
- Advances all active shake instances.
- Removes instances that have expired.

It should be called once per client tick.

#### `getStrength(float tickDelta)`

Returns the combined strength of all active shake instances.

The total is capped at `MAX_STRENGTH`, currently `15.0f`, to prevent stacked effects from producing excessive camera movement.

#### `noiseX(float tickDelta)` and `noiseY(float tickDelta)`

Return interpolated horizontal and vertical noise values.

Both values are interpolated between the previous and current tick's randomized noise, using the supplied tick delta.

These values are intended to be used when applying camera offsets.

#### `clear()`

Removes all active shake instances and resets the stored noise values.

## Networked Screen Shake

`NetworkedScreenShake` provides a server-side method for triggering screen shake on a specific player.

### `shake()`

```java
NetworkedScreenShake.shake(
    player,
    EasingType.QUAD,
    5.0f,
    20
);
```

| Parameter | Description |
|---|---|
| `player` | Player receiving the effect. |
| `easing` | Easing function controlling the shake's decay. |
| `intensity` | Initial shake strength. |
| `ticks` | Duration of the shake, in ticks. |

The method sends the `citrine:screen_shake` packet containing the easing type, intensity, and duration.

The receiving client is responsible for creating and managing the corresponding `ScreenShakeInstance`.

## Example: Combining Screen Effects

Screen effects can be combined to provide more noticeable feedback for gameplay events.

For example, a powerful attack could trigger a brief red flash and a screen shake:

```java
// Server-side
NetworkedScreenFlashManager.sendFlash(
    player,
    10,
    Color.RED,
    EasingType.QUAD
);

NetworkedScreenShake.shake(
    player,
    EasingType.QUAD,
    6.0f,
    15
);
```

This sends both effects to the target player independently.