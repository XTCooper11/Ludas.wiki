# Core API Functions

This page contains every function found in `ludas.h`, organized by their role in the engine.

---

## System
Functions that manage the window, renderer, and global engine state.

* **`bool StartLudas(const char* title, int w, int h, uint32_t flags, const char* APIChoice)`** Initializes SDL3, creates the game window, and sets up the renderer.  
  * *Flags*: Use `LudasFlags` like `VIDEO`, `AUDIO`, `INPUT`, or `LUDAS_EVERYTHING`.
  * *APIChoice*: Set to `"auto"` for the best available driver or specific ones like `"opengl"`.

* **`void CloseALL(SDL_Renderer* renderer, SDL_Window* window)`** The cleanup sequence. Shuts down TTF, destroys the renderer and window, and calls `SDL_Quit`.

* **`bool HasQuit(SDL_Event &event)`** Checks if the current event is `SDL_EVENT_QUIT`. Returns `true` if the user closed the window.

* **`float GetDeltaTime()`** Calculates the time passed since the last frame in seconds. Includes a safety cap of `0.1f` to prevent physics glitches during lag.

* **`void CapFPS(int cap)`** Uses high-precision delays to lock the game to a specific framerate (e.g., `60`).

* **`void TerminalFPS()`** A debug tool that clears the terminal and prints a live FPS counter and monitor.

* **`float GetCenterOf(SDL_Window* window, const char* axis)`** Returns the center coordinate of the window for the specified axis (`"x"` or `"y"`).

* **`void LudasOUT(std::string message)`** A quick wrapper for `std::cout` to log messages to the console.

---

## Object Class
The primary class for all game entities.

### Logic & Rendering
* **`void SetTexture(SDL_Renderer* renderer, const char* file)`** Loads an image into the object. Automatically sets the object's `w` and `h` to the image's original dimensions.
* **`void UpdateState(float deltaTime)`** Applies gravity and integrates velocity into the object's position.
* **`void Render(SDL_Renderer* renderer, const Camera& cam)`** Draws the object to the screen relative to the camera's zoom and position.
* **`void FullUpdate(SDL_Renderer* renderer)`** A "one-stop" method that calculates DeltaTime, updates physics, and renders the object.
* **`std::string GetCurrentState()`** Returns a string containing all debug data (Transform, Appearance, Status, and Physics).
* **`void Destroy()`** Cleans up the object's texture and deletes the object from memory.

### Movement & Input
* **`void PushObject(float xforce, float yforce)`** Adds an instantaneous force to the object's velocity (e.g., for a jump or explosion).
* **`void HandleWASD(float speed)`** Moves the object using W, A, S, D. Automatically normalizes diagonal movement speed.
* **`void HandleArrows(float speed)`** Moves the object using the Arrow keys.
* **`void HandleALLInput(float speed)`** Enables movement for both WASD and Arrow keys simultaneously.
* **`void HandleSideScroll(float speed, float jumpForce, float deltaTime)`** Standard platformer controls (A/D to move, W/Space to jump). Requires `isGrounded` to be true to jump.

---

## Physics & Collision
Functions used to handle interactions between objects.



* **`void UpdateCollider(Object& obj)`** Calculates the Axis-Aligned Bounding Box (AABB) of an object, taking its current rotation (`angle`) into account.
* **`bool IsCollidingWith(const Object& a, const Object& b)`** Returns `true` if the bounding boxes of object A and object B are overlapping.
* **`void CheckFixColliding(Object& a, Object& b)`** Checks for collision and physically separates the objects so they don't overlap. It also resets velocity upon impact.
* **`bool IsGroundedOn(const Object& a, const Object& b)`** Checks specifically if the bottom of object A is touching the top of object B.

---

## Camera Management
Functions for controlling the `Camera` struct and the `mainCamera` instance.

* **`void CameraHandleWASD(Camera& cam, float speed)`** Allows the user to manually fly the camera around using WASD.
* **`void CameraFollowObject(Camera& cam, const Object& obj)`** Hard-locks the camera position to the center of the specified object.
* **`void CameraFollowSmooth(Camera& cam, const Object& target)`** Smoothly glides the camera toward the target using the `cam.smooth` property for cinematic movement.

---

## Group Management
A class to manage and batch-process multiple objects.

* **`void Add(Object* obj)`** Adds an object pointer to the group.
* **`void Remove(Object* obj)`** Removes an object pointer from the group.
* **`void UpdateAll(float deltaTime)`** Runs `UpdateState` for every active object in the group.
* **`void RenderAll(SDL_Renderer* renderer, const Camera& cam)`** Renders every active object in the group.
* **`void CheckCollisionWith(Object& target, callback)`** Checks if any member of the group is colliding with a specific target. If a collision occurs, it triggers the provided callback function.