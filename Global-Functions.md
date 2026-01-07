# Global Functions

---
## Console Interfacing
```cpp
void LudasOUT(std::string message)
```
Same as 'SDL_Log()' or 'std::cout << "Hello World";'
Outputs to the console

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