# Text Areas
The `LudasTextArea` class is a simple way to display static or dynamic text on the screen.

## Making the Text Area
To create a text display define the object like Objects:
```cpp
LudasTextArea myText;
```

Text Areas need text (obviously), so we need to bring in a font. Check this >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts)

But we can set the Text's features in one function.
```cpp
myText.Create("Hello World", 350, 425, font, SDL_Color {255,255,255,255});
```
Lets go through each condition.
- **"Hello World"** this is the text displayed in the button, dont put NULL deal with it you need text.
- **350** this is X position.
- **425** this is the Y position.
- **font** this is the font. (if you need help with getting fonts >> [Fonts](https://github.com/The-Ludas-Project/The-Ludas-Framework/wiki/Fonts))
- **SDL_Color {255,255,255,255}** this is the color of the text. (RGBA)

Now we need to make the text appear on screen which defeats the purpose without rendering the text.

SIMPLE just like Objects:
```cpp
myText.Render();
```

---

Full Example with text:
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
    LudasTextArea myText;
    myText.Create("Hello World", GetCenterOf(window,"x"), GetCenterOf(window, "y"), font, SDL_Color {255,255,255,255});

    //standard vars
    bool running = true;
    SDL_Event event;

    while (running) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) running = false;
        }

        // Set the background color
        SDL_SetRenderDrawColor(renderer, 5, 5, 20, 255); // dark blue

        // Apply that color to the whole screen and wipe everyhting else
        SDL_RenderClear(renderer);

        myText.Render(); // render the button

        // Show the result
        SDL_RenderPresent(renderer); // THIS IS LAST

    }
    TTF_CloseFont(font); // always close the font
    CloseALL(renderer, window); // close Ludas
    return 0;
}
}
```