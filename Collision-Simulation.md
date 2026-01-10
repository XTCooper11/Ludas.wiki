This shows of the new square colliders provided in Ludas 0.2 Alpha.
You can move the "Platform" and the "block" is completely bound by physics with gravity and colliders.

You need 2 images to run this yourself, look for the SetTexturePNG functions and add in your own image(s).
the Ludas Logos I used are available in the source in the "images" folder.

```cpp
#define LUDAS_INSTANCE // USE THIS
#include "ludas.h" // AND THIS ONE

int main() {
    //Initialize Ludas
    if (!StartLudas("Ludas Test", 1200, 1000, LUDAS_EVERYTHING, "vulkan")) {
        return -1;
    }
    //Create the platform centered in the x but low on the y
    // remember the y is upside down higher is down
    Object Platform;
    Platform.xcord = GetCenterOf(window, "x");
    Platform.ycord = 800;

    //Im using Ludas Logos which can be found in the image folder
    Platform.SetTexture(renderer, "ludasrect.png"); //use any (Png) image

    Platform.hasCollider = true;
    UpdateCollider(Platform); // A courtesy setting of the collider
    Platform.isStatic = true; // We will move it with code and dont want the other object to affect it

    // Now for the box on the platform, same-ish process at the Platform
    Object block;
    block.xcord = GetCenterOf(window, "x");
    block.ycord = 200;

    block.SetTexture(renderer, "ludas.png");

    block.hasCollider = true;
    UpdateCollider(block);
    // We DONT want to make it static we want physics
    block.affectPhysics = true;

    //Camera
    Camera& cam = mainCamera;
    cam.x = 300;
    cam.y = 100;
    mainCamera.zoom = 0.6f;   // zoom out slightly

    // declare loop vars
    SDL_Event event;
    bool run = true;

    while (run) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) run = false;
        }

        Platform.HandleWASD(0.2); // lets the platform move around

        // Physics calculations first
        block.UpdateState(GetDeltaTime());
        Platform.UpdateState(GetDeltaTime());
        CheckFixColliding(Platform, block);

        // Rendering
        SDL_SetRenderDrawColor(renderer, 30, 30, 30, 255); // Dark background
        SDL_RenderClear(renderer);

        block.Render(renderer, mainCamera); // render the block
        Platform.Render(renderer, mainCamera); // render the platform

        SDL_RenderPresent(renderer);
    }
    //close all before exiting
    CloseALL(renderer, window);
    return 0;
}
```