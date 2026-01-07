# Global Variables
There might only be 2 but they support the whole application.

This is the reference of the window lots of functions require this. Ludas API handles calling this mostly but if you jump around Ludas prepare to use it.
```cpp
SDL_Window* window;
```

This is the reference to the renderer powered by one of the rendering API's (opengl, vulkan, metal, etc), this goes in the window.
```cpp
SDL_Renderer* renderer;
```