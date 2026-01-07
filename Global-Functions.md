# Global Functions

---
## Console Interfacing
```void LudasOUT(std::string message)```
Same as 'SDL_Log()' or 'std::cout << "Hello World";'
Outputs to the console

## Application management
```bool StartLudas(const char* title, int w, int h, uint32_t flags, const char* APIChoice)```
- title: name the window, literally anything
- w, h: the width and height of the window
- flags: what do you want Ludas to load, what do you want to use >> VIDEO, AUDIO, INPUT (or LUDAS_EVERYTHING for all 3)
- APIChoice: What rendering API to use, see [here](https://github.com/XTCooper11/Ludas/wiki/What-Rendering-API%3F) for some help choosing