# Basic Window Open
This script ONLY opens a window and renders background color but nothing else this is the most **basic** code:
> Having the ```#define LUDAS_INSTANCE``` at the top is VERY important
```cpp
#define LUDAS_INSTANCE // Cant stress how important
#include "ludas.h" // also a *little* important

int main() {
    //Make sure to start everything
    if (!StartLudas("It Works!", 800, 600, LUDAS_EVERYTHING, "vulkan")) {
        return -1;
    }
    else {
        LudasOUT("Good to Go!");
    }

    //You need a variable to let the loop run and the event variable
    bool run = true;
    SDL_Event event;
    while (run) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) run = false; // check to see if it has been closed if so close with it
        }

        // SET the background color
        SDL_SetRenderDrawColor(renderer, 255, 0, 0, 255); // Red

        // APPLY that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        //We dont have anything to render right now but it goes here >> "player.Render(renderer);" would live here

        // SHOW the result
        SDL_RenderPresent(renderer); // THIS IS LAST
    }
    //When you exit make sure to shut it down
    CloseALL(renderer,window);
    return 0;
}
```
## Result 
<img width="853" height="675" alt="Screenshot 2026-01-07 002940" src="https://github.com/user-attachments/assets/9484d795-b892-4efc-8118-de897cba6eeb" />
