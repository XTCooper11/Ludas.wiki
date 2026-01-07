# Global Functions
These will power and control the landscape of Ludas

```cpp
bool StartLudas(const char* title, int w, int h, uint32_t flags, const char* APIChoice)
```
- title: the name of the window
- w and h: the **w**idth and **h**eight of your window
- flags: tell Ludas what you need, options >> VIDEO, AUDIO, INPUT << Yes ALL CAPS
- APIChoice: what rendering API for SDL3 to use *below can help more*
---
APIChoice | Description | Platform / Notes
"auto" | Let SDL pick the best available renderer | Will choose from below for you
"opengl" | Hardware-accelerated 2D rendering via OpenGL | Cross-platform (recommended for stability)
"vulkan" | Hardware-accelerated 2D rendering via Vulkan | Cross-platform, requires modern drivers (recommended for power)
"metal" | Hardware-accelerated 2D rendering via Metal | macOS only
"direct3d11" | Hardware-accelerated 2D rendering via Direct3D 11 | Windows only
"software" | CPU-based rendering, no GPU acceleration | Works everywhere, slow, fallback option
---
```cpp
float GetDeltaTime()
```
- Will return the deltaTime as a float

```cpp
bool HasQuit(SDL_Event &event)
```
- event: pass in ```SDL_Event event;``` to get back a Boolean if the window has been closed. 



