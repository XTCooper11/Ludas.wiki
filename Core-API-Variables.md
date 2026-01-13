# Variable Reference

This page documents the variables, properties, and constants used to control the state of your game.

---

## Global
These are the core handles and settings used to manage the window and renderer.

| Variable | Type | Description |
| :--- | :--- | :--- |
| `window` | `SDL_Window*` | The pointer to the OS window. Managed by `StartLudas`. |
| `renderer` | `SDL_Renderer*` | The hardware-accelerated drawing context. |
| `mainCamera` | `Camera` | The global camera instance used by all `Render()` calls. |

---

## Object Class
Every `Object` instance contains these variables to define its state in the game world.

### Transform & Movement
* **`xcord`, `ycord`** (`float`): The center-based position of the object in world space.
* **`w`, `h`** (`float`): The width and height of the object (usually set automatically by `SetTexture`).
* **`scale`** (`float`): Multiplier for the object size (Default: `1.0`).
* **`angle`** (`float`): Rotation in degrees (Default: `0.0`).
* **`xvel`, `yvel`** (`float`): Current velocity on each axis.
* **`gravity`** (`float`): The downward force applied during `UpdateState` (Default: `98.0`).

### Appearance
* **`texture`** (`SDL_Texture*`): Pointer to the loaded image data.
* **`color[4]`** (`int`): RGBA color modulation (e.g., `{255, 255, 255, 255}`).
* **`flip`** (`SDL_FlipMode`): Used to flip the texture horizontally or vertically (`SDL_FLIP_HORIZONTAL`, etc.).

### State & Physics Flags
* **`isActive`** (`bool`): If false, the object stops updating and rendering.
* **`affectPhysics`** (`bool`): If true, gravity and velocity are applied.
* **`hasCollider`** (`bool`): If true, the object participates in collision detection.
* **`isStatic`** (`bool`): Marks an object that doesn't move (like a wall or floor).
* **`isGrounded`** (`bool`): Tracks if the object is currently touching a floor.
* **`tag`** (`std::string`): A custom label used to identify objects (e.g., "player", "enemy").
* **`collider[4]`** (`float`): Stores the calculated AABB boundaries (`MIN_X`, `MAX_X`, `MIN_Y`, `MAX_Y`).

---

## Camera Struct
The Camera determines how the world is projected onto your screen.

| Variable | Type | Description |
| :--- | :--- | :--- |
| **`x`, `y`** | `float` | The world coordinates the camera is currently looking at. |
| **`zoom`** | `float` | The magnification level. `2.0` is 2x zoom; `0.5` is zoomed out. |
| **`smooth`** | `float` | The interpolation speed used by `CameraFollowSmooth`. |

---

## Enums & Constants
These are used to pass specific settings into functions.

### LudasFlags (Initialization)
* `VIDEO`: Enable windowing and rendering.
* `AUDIO`: Enable sound systems.
* `INPUT`: Enable controller support.
* `UI`: Enable font rendering.
* `WINDOWED` / `FULLSCREEN`: Set window mode.
* `LUDAS_EVERYTHING`: Initializes all systems.

### ColliderBarrier (Array Indices)
Used to access specific edges of the `obj.collider` array:
* `MIN_X` (0): The left edge.
* `MAX_X` (1): The right edge.
* `MIN_Y` (2): The top edge.
* `MAX_Y` (3): The bottom edge.