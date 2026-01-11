# Slider
The `LudasSlider` class is a simple way to collect 0.0 to 1.0 float values.

## Making the Slider
To create a slider define the slider like Objects:
```cpp
LudasSlider mySlider;
```

We can set the Text's features in one function.
```cpp
mySlider.Create(200, 100, 350, 10, 0.5);
```
Lets go through each condition.
- **200** this is the X position.
- **100** this is the Y position.
- **350** this is the width.
- **10** this is the height.
- **0.5** this is the starting point, what value to start with on the slider.

No to make it appear on screen

SIMPLE just like Objects:
```cpp
mySlider.Render();
```
You need like the text input to update in the ```SDL_PollEvent```
```cpp
mySlider.Update(event);
```
CONTEXT EXAMPLE:
```cpp
        while (SDL_PollEvent(&event)) {
            // check if has closed
            if (HasQuit(event)) running = false;
            mySlider.Update(event);
        }
```
Like the Text area we need a way to get the value. See the example below for it to work with a button.
---

Full Example with button & slider:
```cpp
#define LUDAS_INSTANCE 
#include "ludas.h"
#include "ludas_ui.h" // Must include for UI

int main() {
    //start Ludas
    if (!StartLudas("UI Slider Input", 1280, 720, LUDAS_EVERYTHING, "auto")) return -1;

    //load font
    TTF_Font* font = TTF_OpenFont("VCR_OSD_MONO.ttf", 24);
    if (!font) {
        LudasOUT(SDL_GetError());
        return -1;
    }

    // make the input
    LudasSlider mySlider;
    mySlider.Create(200, 100, 350, 10, 0.5);

    // make button
    LudasButton myButton;
    myButton.Create("Click", 200, 300, 250, 50, font);


    //standard vars
    bool running = true;
    SDL_Event event;

    // main loop
    while (running) {
        while (SDL_PollEvent(&event)) {
            // check if has closed
            if (HasQuit(event)) running = false;
            mySlider.Update(event);
            if (myButton.Clicked(event)) {
                LudasOUT(std::to_string(mySlider.value));
            }
        }

        // Set the background color
        SDL_SetRenderDrawColor(renderer, 5, 5, 20, 255); // dark blue

        // Apply that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        // render order does not really matter, it only maters if
        // you have overlapping items the one rendered last is on top
        mySlider.Render();
        myButton.Render();


        // Show the result
        SDL_RenderPresent(renderer); // THIS IS LAST

    }
    TTF_CloseFont(font); // always close the font
    CloseALL(renderer, window); // close Ludas
    return 0; // close program
}
```