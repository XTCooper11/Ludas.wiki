# Progress Bar
## Making the Bar
To make the bar works similar to making a Object.
```cpp
LudasProgressBar myBar;
```

But we can set the Button's features in one function.
```cpp
myBar.Create(200,300,250,50, SDL_Color{255,0,0,255});
```
Lets go through each condition.
- **200** this is X position.
- **300** this is Y position.
- **250** this is the width.
- **50** this is the height.
- **SDL_Color{255,0,0,255}** this is the color of the slider. (RGBA) The current example is showing red.

Now render the progress bar. SIMPLE
```cpp
myBar.Render();
```
Simple as this. put it in the render process.


We need to feed a float into the bar for it to show.
Any float really works but below will show a example of a Progress Bar matching a Slider.

---

Full Example with slider & bar:
```cpp
#define LUDAS_INSTANCE 
#include "ludas.h"
#include "ludas_ui.h" // Must include for UI

int main() {
    //start Ludas
    if (!StartLudas("UI Progress Bar & Slider", 1280, 720, LUDAS_EVERYTHING, "auto")) return -1;

    // make the input
    LudasSlider mySlider;
    mySlider.Create(200, 100, 350, 10, 0.5);

    // make bar
    LudasProgressBar myBar;
    myBar.Create(200,300,250,50, SDL_Color{255,0,0,255});

    //standard vars
    bool running = true;
    SDL_Event event;

    // main loop
    while (running) {
        while (SDL_PollEvent(&event)) {
            // check if has closed
            if (HasQuit(event)) running = false;
            // update the slider
            mySlider.Update(event);
        }

        // make the bar match the slider
        myBar.SetValue(mySlider.value);

        // Set the background color
        SDL_SetRenderDrawColor(renderer, 5, 5, 20, 255); // dark blue

        // Apply that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        // render order does not really matter, it only maters if
        // you have overlapping items the one rendered last is on top
        mySlider.Render();
        myBar.Render();


        // Show the result
        SDL_RenderPresent(renderer); // THIS IS LAST

    }
    CloseALL(renderer, window); // close Ludas
    return 0; // close program
}
```