# Buttons
## Making the Button
To make the button works similar to making a Object.
```cpp
LudasButton myButton;
```

Buttons need text, so we need to bring in a font. Check this >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts)

But we can set the Button's features in one function.
```cpp
myButton.Create("Button", 410, 350, 140, 45, Font);
```
Lets go through each condition.
- **"Button"** this is the text displayed in the button, dont put NULL deal with it you need text.
- **410** this is X position.
- **350** this is the Y position.
- **140** this is the width.
- **45** this is the height.
- **Font** this is the Font (if you need help >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts))

## Using the Button
In the while loop for ```SDL_PollEvent(&event)``` check the buttons state.
```cpp
while (SDL_PollEvent(&event)) {
    if (myButton.Clicked(event)) {
        // Logic for when the button is clicked goes here
        SDL_Log("Button was clicked!");
    }
}
```
This will check for when the button has been clicked and execute what ever code is put inside.

Now we need to make the button appear on screen so the user knows where to click.

SIMPLE just like Objects:
```cpp
myButton.Render();
```

---

Full Example with button:
```cpp
#define LUDAS_INSTANCE 
#include "ludas.h"
#include "ludas_ui.h"

int main(int argc, char* argv[]) {
    //start Ludas
    if (!StartLudas("Static UI vs Moving World", 1280, 720, LUDAS_EVERYTHING, "auto")) return -1;
    
    //load font
    TTF_Font* font = TTF_OpenFont("VCR_OSD_MONO.ttf", 24);
    if (!font) {
        LudasOUT(SDL_GetError());
        return -1;
    }

    // make the button
    LudasButton myButton;
    myButton.Create("Test", GetCenterOf(window, "x"), GetCenterOf(window, "y"), 250, 75, font);
    
    //camera set up
    Camera cam;
    cam.zoom = 0.6;

    //standard vars
    bool running = true;
    SDL_Event event;

    while (running) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) running = false;

            // Button Logic
            if (myButton.Clicked(event)) {
                LudasOUT("Button clicked");
            }
        }

        // Set the background color
        SDL_SetRenderDrawColor(renderer, 5, 5, 20, 255); // dark blue

        // Apply that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        myButton.Render(); // render the button

        // Show the result
        SDL_RenderPresent(renderer); // THIS IS LAST

    }
    TTF_CloseFont(font); // always close the font
    CloseALL(renderer, window); // close Ludas
    return 0;
}
```