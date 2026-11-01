# Rendering Utilities

This page covers the rendering utilities provided by Citrine, including custom world-space geometry and texture rendering.

## Quad Renderer

`QuadRenderer` provides utilities for rendering 2D textured quads in the Minecraft world. Quads can be rendered immediately or scheduled to render over a specified duration.

Scheduled quads support:
- Custom positioning, dimensions, and rotation.
- Texture selection and UV tiling.
- Configurable opacity and fading.
- Scaling and animated scale-up effects.
- Continuous rotation around a selected axis.
- Tick-based and frame-based lifetimes.
- Server-side scheduling and client synchronization.

All methods are found in:

`org.carpentry.citrine.api.render`

### Initialization

The renderer must be initialized on the client.

Call `QuadRenderer.init()` during client initialization:

```java
@Override
public void onInitializeClient() {
    QuadRenderer.init();
}
```

This registers the client tick event and networking receivers responsible for updating and rendering scheduled quads.

**Important:** Do not initialize the renderer multiple times. Doing so can register duplicate event listeners and packet receivers.

### Scheduling Quads

The primary method for scheduling a quad is `scheduleClient()`.

```java
QuadRenderer.scheduleClient(
    pos,
    width,
    height,
    rotation,
    scale,
    texture,
    duration,
    fade,
    fadeStart,
    scaleUp,
    scaleStart,
    scaleFactor,
    alpha,
    tileTexture
);
```

| Parameter | Description |
|---|---|
| `pos` | World-space position of the quad (`Vec3d`). |
| `width` | Width of the quad. |
| `height` | Height of the quad. |
| `rotation` | Rotation around the X, Y, and Z axes (`Vec3d`, in degrees). |
| `scale` | Initial scale multiplier. |
| `texture` | Texture identifier. |
| `duration` | How long the quad remains rendered, in ticks. |
| `fade` | Whether the quad fades out. |
| `fadeStart` | Tick at which fading begins. |
| `scaleUp` | Whether the quad scales up over time. |
| `scaleStart` | Tick at which scaling begins. |
| `scaleFactor` | Final scale multiplier relative to the initial scale. |
| `alpha` | Initial opacity, from `0.0` to `1.0`. |
| `tileTexture` | Whether the texture should tile to preserve its proportions rather than stretch. |

The quad is automatically removed once its duration expires.

### Rotation and Spinning

Quads can be configured to continuously rotate around a specified axis.

Use the overload accepting `SpinAxis` and `rotMult`:

```java
QuadRenderer.scheduleClient(
    pos, width, height, rotation, scale, texture,
    duration, fade, fadeStart, scaleUp, scaleStart,
    scaleFactor, alpha,
    QuadRenderer.SpinAxis.Y, 2.0f,
    tileTexture
);
```

Available rotation axes:

- `SpinAxis.X`
- `SpinAxis.Y`
- `SpinAxis.Z`

`rotMult` determines the number of degrees rotated per tick.

A value of `0` disables continuous rotation.

### Frame-Based Rendering

By default, scheduled quads use tick-based lifetimes. Citrine also provides frame-based alternatives.

**`scheduleClientFrames()`**

Schedules a quad for a specified number of rendered frames rather than ticks.

```java
QuadRenderer.scheduleClientFrames(
    pos, width, height, rotation, scale, texture,
    durationFrames, fade, fadeStartFrame,
    scaleUp, scaleStartFrame, scaleFactor,
    alpha, tileTexture
);
```

This is useful for visual effects that should progress independently of the game's tick rate.

**`scheduleClient240Hz()`**

Provides a convenient alternative for effects designed around a 240 FPS reference.

```java
QuadRenderer.scheduleClient240Hz(
    pos, width, height, rotation, scale, texture,
    duration, fade, fadeStart,
    scaleUp, scaleStart, scaleFactor,
    alpha, tileTexture
);
```

The supplied duration and animation timings are converted according to the client's current FPS.

### Server-Side Rendering

Quads can also be scheduled from the server using `scheduleCommon()`.

```java
QuadRenderer.scheduleCommon(
    serverWorld,
    pos, width, height, rotation, scale, texture,
    duration, fade, fadeStart,
    scaleUp, scaleStart, scaleFactor,
    alpha, tileTexture
);
```

The renderer sends the quad's parameters to players in the specified `ServerWorld`, where the effect is scheduled on their clients.

An additional overload supports continuous rotation:

```java
QuadRenderer.scheduleCommon(
    serverWorld,
    pos, width, height, rotation, scale, texture,
    duration, fade, fadeStart,
    scaleUp, scaleStart, scaleFactor,
    alpha, QuadRenderer.SpinAxis.Y, 2.0f,
    tileTexture
);
```

**Note:** Server-side scheduling broadcasts to every player in the specified world. It does not currently provide a per-player targeting option.

### Immediate Rendering

`renderImmediate()` renders a quad directly rather than scheduling it.

```java
QuadRenderer.renderImmediate(
    matrices,
    cameraPosition,
    pos,
    width,
    height,
    rotation,
    scale,
    texture,
    alpha,
    tileTexture
);
```

Unlike scheduled rendering, immediate rendering does not automatically handle lifetime, fading, or animation. It must be called from an appropriate rendering context.

### Managing Scheduled Quads

Citrine provides methods for clearing scheduled effects:

| Method | Description |
|---|---|
| `clearAllQuads()` | Removes all scheduled tick-based and frame-based quads. |
| `clearFrameQuads()` | Removes only frame-based quads. |
| `getRenderableQuads(Vec3d camPos, float partialTicks)` | Retrieves scheduled quads as renderable objects. |

### Example: Spinning, Fading Quad

```java
QuadRenderer.scheduleClient(
    player.getPos().add(0, 1, 0),
    2.0f,
    2.0f,
    new Vec3d(0, 0, 0),
    1.0f,
    new Identifier("mymod", "textures/effect.png"),
    40,
    true,
    20,
    true,
    0,
    3.0f,
    1.0f,
    QuadRenderer.SpinAxis.Y,
    5.0f,
    false
);
```

This creates a quad above the player that:
- Remains visible for 40 ticks.
- Begins fading after 20 ticks.
- Scales up to three times its original size.
- Rotates around the Y axis.
- Uses the specified texture without tiling.

### Texture Tiling

The `tileTexture` parameter controls how textures are mapped onto quads.

- `false`: Stretches the texture to fill the entire quad.
- `true`: Repeats the texture UVs to preserve its proportions.

This is useful when rendering effects with non-square textures on differently proportioned quads.

---

# Cube Renderer

`CubeRenderer` provides a utility for rendering textured 3D cubes directly into the Minecraft world. Cubes can have individual textures for each of their six faces, custom dimensions, rotation, scaling, transparency, and timed animations.

It also manages the rendering of queued `QuadRenderer` objects, allowing both renderers to share a world-rendering pass.

**Package:** `org.carpentry.citrine.api.render`

## Initialization

Call `CubeRenderer.init()` from your client initializer.

```java
@Override
public void onInitializeClient() {
    CubeRenderer.init();
}
```

This registers the client tick event, networking receiver, world-render event, and texture-size resource reload listener.

`CubeRenderer.init()` is client-side and should not be called from common initialization.

## TextureFaceData

`TextureFaceData` stores the textures used by each face of a cube.

The six faces are represented by the following constants:

| Constant | Face |
|---|---|
| `FRONT` | Front |
| `BACK` | Back |
| `TOP` | Top |
| `BOTTOM` | Bottom |
| `RIGHT` | Right |
| `LEFT` | Left |

Create a `TextureFaceData` instance by supplying an identifier for each face:

```java
CubeRenderer.TextureFaceData textures =
    new CubeRenderer.TextureFaceData(
        new Identifier("example", "textures/cube/front.png"),
        new Identifier("example", "textures/cube/back.png"),
        new Identifier("example", "textures/cube/top.png"),
        new Identifier("example", "textures/cube/bottom.png"),
        new Identifier("example", "textures/cube/right.png"),
        new Identifier("example", "textures/cube/left.png")
    );
```

If all six faces should use the same texture, use `fromSingleTexture()` instead:

```java
CubeRenderer.TextureFaceData textures =
    CubeRenderer.TextureFaceData.fromSingleTexture(
        new Identifier("example", "textures/cube.png")
    );
```

Individual textures can be retrieved using `get(int faceIndex)` or the corresponding getter methods:

- `getFront()`
- `getBack()`
- `getTop()`
- `getBottom()`
- `getRight()`
- `getLeft()`

## Scheduling cubes

### `scheduleClient()`

Schedules a cube for rendering on the client.

```java
CubeRenderer.scheduleClient(
    pos,
    width, height, depth,
    rotation,
    scale,
    textures,
    duration,
    fade,
    fadeStart,
    scaleUp,
    scaleStart,
    scaleFactor,
    alpha,
    tileTexture
);
```

| Parameter | Description |
|---|---|
| `pos` | World position of the cube (`Vec3d`). |
| `width` | Width of the cube. |
| `height` | Height of the cube. |
| `depth` | Depth of the cube. |
| `rotation` | Rotation around the X, Y, and Z axes, in degrees. |
| `scale` | Base scale of the cube. |
| `textures` | `TextureFaceData` containing the six face textures. |
| `duration` | How long the cube remains queued, in ticks. |
| `fade` | Whether the cube fades out near the end of its lifetime. |
| `fadeStart` | Tick at which the fade animation begins. |
| `scaleUp` | Whether the cube scales up during its lifetime. |
| `scaleStart` | Tick at which the scaling animation begins. |
| `scaleFactor` | Final scale multiplier relative to the base scale. |
| `alpha` | Base opacity, from `0.0` to `1.0`. |
| `tileTexture` | Whether textures should tile to preserve their proportions. |

A duration of `0` or less is ignored.

### `scheduleCommon()`

Schedules a cube for rendering on the clients of every player in a given `ServerWorld`.

Its parameters are equivalent to `scheduleClient()`, but it takes a `ServerWorld` as its first argument.

```java
CubeRenderer.scheduleCommon(
    world,
    pos,
    width, height, depth,
    rotation,
    scale,
    textures,
    duration,
    fade,
    fadeStart,
    scaleUp,
    scaleStart,
    scaleFactor,
    alpha,
    tileTexture
);
```

This sends the cube's rendering data through the `citrine:cube_render` packet. The server does not render the cube itself; each receiving client schedules it locally.

## Frame-timed rendering

### `scheduleClient240Hz()`

Provides an alternative scheduling method that accepts durations expressed relative to a 240 FPS reference.

```java
CubeRenderer.scheduleClient240Hz(
    pos,
    width, height, depth,
    rotation,
    scale,
    textures,
    duration,
    fade,
    fadeStart,
    scaleUp,
    scaleStart,
    scaleFactor,
    alpha,
    tileTexture
);
```

The supplied timing values are converted using the client's current FPS before being passed to the frame-timed queue.

This is intended for effects that need finer timing than ordinary tick-based scheduling.

**Note:** The current implementation uses the FPS value at scheduling time. It does not continuously recalculate the duration if the client's FPS changes.

## Animations

### Fading

When `fade` is enabled, the cube gradually loses opacity after `fadeStart`.

The fade progresses over the remaining lifetime of the cube.

### Scaling

When `scaleUp` is enabled, the cube gradually scales from its base scale toward the configured `scaleFactor`.

The scaling uses a quadratic progression, producing a gradual acceleration rather than a linear change.

For example, a `scaleFactor` of `2.0f` results in a final scale twice the original scale.

### Rotation

The `rotation` parameter accepts a `Vec3d`, with each component representing the rotation in degrees:

```java
Vec3d rotation = new Vec3d(
    45.0, // X
    90.0, // Y
    0.0   // Z
);
```

The renderer applies rotations in Y, X, then Z order.

## Texture tiling

The `tileTexture` parameter determines how textures are mapped onto cube faces.

- `false`: The texture is stretched across the entire face.
- `true`: UV coordinates are adjusted according to the texture's aspect ratio, allowing the texture to tile instead of being stretched out of proportion.

Texture dimensions are cached by identifier and cleared when client resources reload.

## Clearing queued cubes

| Method | Description |
|---|---|
| `clearAllCubes()` | Clears both the tick-based and frame-timed cube queues. |
| `clearFrameQuads()` | Currently clears the tick-based cube queue; see the implementation note below. |

## Example

A simple cube effect with separate face textures, rotation, and a fade-out animation:

```java
CubeRenderer.TextureFaceData textures =
    CubeRenderer.TextureFaceData.fromSingleTexture(
        new Identifier("example", "textures/effects/cube.png")
    );

CubeRenderer.scheduleClient(
    player.getPos(),
    1.0f, 1.0f, 1.0f,
    new Vec3d(0, 45, 0),
    1.0f,
    textures,
    40,
    true,
    20,
    false,
    0,
    1.0f,
    1.0f,
    false
);
```

This schedules a one-block-sized cube at the player's position. It rotates by 45 degrees around the Y axis, remains visible for 40 ticks, and fades during the final 20 ticks.

## Implementation notes

- `CubeRenderer` also renders queued `QuadRenderer` objects. You do not need a separate world-render event for those queued quads.
- Cube faces are sorted by their distance from the camera before rendering.
- The renderer uses depth testing, blending, and face culling.
- Each cube is represented by six independently rendered faces, allowing each face to have its own texture.