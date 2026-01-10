# Global Functions

---
## Console Interfacing
```cpp
void LudasOUT(std::string message)
```
Same as 'SDL_Log()' or 'std::cout << "Hello World";'
Outputs to the console
```cpp
void TerminalFPS()
```
Turns the terminal into a debug viewer showing the FPS. **Other Debug functions wont work because it clears the terminal to "update" its values** 

## Application management
```cpp
bool StartLudas(const char* title, int w, int h, uint32_t flags, const char* APIChoice)
```
- title: name the window, literally anything
- w, h: the width and height of the window
- flags: what do you want Ludas to load, what do you want to use >> VIDEO, AUDIO, INPUT (or LUDAS_EVERYTHING for all 3)
- APIChoice: What rendering API to use, see [here](https://github.com/XTCooper11/Ludas/wiki/What-Rendering-API%3F) for some help choosing

```cpp
void CloseALL(SDL_Renderer* renderer, SDL_Window* window)
```
Closes and destroys the current context by taking in the 'renderer' and the 'window' to destroy them before closing SDL

```cpp
float GetCenterOf(SDL_Window* window, const char* axis)
```
Returns a float of the center of either given axis, use for centering objects >> ```player.xcord = GetCenterOf(window, "x");```

```cpp
void CapTo240FPS()
```
Use at the very end of your main loop to cap the FPS at 240 for stability. It waits to keep at 240 FPS but if hardware starts falling behind it will open the gates and stop slowing down rendering.
```cpp
void CapTo120FPS()
```
Same as ```CapTo240FPS()``` but for 120 FPS.

```cpp
void CapTo60FPS()
```
Same as ```CapTo240FPS()``` but for 60 FPS.
## States
```cpp
float GetDeltaTime()
```
returns the deltaTime as a float use like >> ``` float dt = GetDeltaTime();```

```cpp
bool HasQuit(SDL_Event &event)
```
returns a true or false if the current context has been closed this is typically your cue to break the main game loop use >>>
```
    bool run = true;
    SDL_Event event;
    while (run) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) {
                run = false;
            }
        }
    }
```
## Collisions
```cpp
inline void UpdateCollider(Object& obj)
```
Pass in any object ```UpdateCollider(player);``` and it will set its collider values automatically to the width and height of the object.
```cpp
inline bool IsCollidingWith(const Object& a, const Object& b)
```
Pass in 2 objects and it will return a Boolean if they are colliding.
```cpp
inline void CheckFixColliding(Object& a, Object& b)
```
This does everything it will automatically check if the 2 objects are colliding and fix it if so. Call this **BEFORE** rendering for the best experience.

## Camera
```cpp
void CameraHandleWASD(Camera& cam, float speed)
```
Input handling for a independent camera, not to be used if following a object.

```cpp
void CameraFollowObject(Camera& cam, const Object& obj)
```
Takes the camera name and a Object and "hard" follows it locking to it.
```cpp
inline void CameraFollowSmooth(Camera& cam, const Object& target)
```
Same as ```CameraFollowObject(Camera& cam, const Object& obj)``` but follows the Object smoothly with a dragging style.
