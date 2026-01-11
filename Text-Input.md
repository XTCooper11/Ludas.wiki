# Text Input
The `LudasInputArea` class is a simple way to get text on the screen provided by the user.

## Making the Input Area
To create a Text Input, its simple like normal Objects:
```cpp
LudasInputArea myInput;
```

Input Areas need text (obviously), so we need to bring in a font. Check this >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts)

But we can set the Input's features in one function.
```cpp
myInput.Create(400, 325,200,100, font);
```
Lets go through each condition.
- **400** this is X position.
- **325** this is Y position.
- **200** this is the width.
- **100** this is the height
- **font** this is the font. (if you need help with getting fonts >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts))

In out event loop we need to ```Update``` the input area.
```cpp
myInput.Update(event);
```
CONTEXT EXAMPLE:
```cpp
while (SDL_PollEvent(&event)) {
    if (HasQuit(event)) running = false;
    myInput.Update(event);
}
```
Whats the point if input if we cant actually get it. You can use a button click to take the current input text and store it in a variable. See the full example below on how buttons and text input work together.

---

Full Example with text & button:
```cpp
#define LUDAS_INSTANCE 
#include "ludas.h"
#include "ludas_ui.h" // Must include for UI

int main() {
    //start Ludas
    if (!StartLudas("UI Text Input", 1280, 720, LUDAS_EVERYTHING, "auto")) return -1;

    //load font
    TTF_Font* font = TTF_OpenFont("VCR_OSD_MONO.ttf", 24);
    if (!font) {
        LudasOUT(SDL_GetError());
        return -1;
    }

    // make the input
    LudasInputArea myInput;
    myInput.Create(325, 400, 250, 50, font);

    //make the button
    LudasButton myButton;
    myButton.Create("Click Me!", 325, 300, 250, 50, font);

    //standard vars
    bool running = true;
    SDL_Event event;

    // main loop
    while (running) {
        while (SDL_PollEvent(&event)) {
            // check if has closed
            if (HasQuit(event)) running = false;
            // Update myInput
            myInput.Update(event);
            //check if the button has been clicked
            if (myButton.Clicked(event)) {
                //You can just output "myInput.text" but this is for the example | LudasOUT(myInput.text);
                std::string text = myInput.text;
                LudasOUT(text);
            }
        }

        // Set the background color
        SDL_SetRenderDrawColor(renderer, 5, 5, 20, 255); // dark blue

        // Apply that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        // render order does not really matter, it only maters if
        // you have overlapping items the one rendered last is on top

        myInput.Render(); // render the input
        myButton.Render(); // render the button

        // Show the result
        SDL_RenderPresent(renderer); // THIS IS LAST

    }
    TTF_CloseFont(font); // always close the font
    CloseALL(renderer, window); // close Ludas
    return 0; // close program
}
```