# Camera movement + collision system simulation 
This has a player who can move with WASD and has a smooth camera following it. 2 Objects one is static and wont move the other can be moved by the player.
```cpp
#define LUDAS_INSTANCE
#include "ludas.h"

int main() {
    // Initialize Ludas
    if (!StartLudas("Ludas Test", 1200, 1000, LUDAS_EVERYTHING, "vulkan")) {
        return -1;
    }
    //Create the player
    Object Player;
    Player.xcord = GetCenterOf(window, "x");
    Player.ycord = 800;
    Player.SetTexture(renderer, "ludasrect.png");

    Player.hasCollider = true; // make sure it can interact with things
    Player.isStatic = false; // we want it to move
    UpdateCollider(Player);

    //Refrence
    Object Reference; //the static refrence
    Reference.xcord = GetCenterOf(window, "x");
    Reference.ycord = 400;
    Reference.SetTexture(renderer, "ludas.png");
    Reference.isStatic = true; //dont move
    Reference.hasCollider = true; // do stop things

    //Refrence2
    Object Reference2; // movable refrence
    Reference2.xcord = GetCenterOf(window, "x") + 700;
    Reference2.ycord = 400;
    Reference2.SetTexture(renderer, "ludas.png");
    Reference2.isStatic = false; // yes move
    Reference2.hasCollider = true; // yes detect

    //Camera
    Camera& cam = mainCamera;
    cam.x = Player.xcord;
    cam.y = Player.ycord;
    mainCamera.zoom = 0.6f;   // zoom out slightly
    mainCamera.smooth = 6.0f; // cinematic follow

    // required vars
    SDL_Event event;
    bool run = true;

    while (run) {
        while (SDL_PollEvent(&event)) {
            if (HasQuit(event)) run = false; //check if quit
        }
        /*
        IT IS BETTER TO DO PHYSICS BEFORE RENDERING
        */

        //Check all collsions
        CheckFixColliding(Player, Reference);
        CheckFixColliding(Player, Reference2);
        CheckFixColliding(Reference2, Reference);

        // Move the player
        Player.HandleWASD(0.2f);
        CameraFollowSmooth(cam, Player); // camera follows player

        // Rendering starts with clear and BG
        SDL_SetRenderDrawColor(renderer, 30, 60, 100, 255); // blue
        SDL_RenderClear(renderer);

        // Render relative to camera
        Reference.Render(renderer, cam);        // Order of rendering really doesnt matter
        Player.Render(renderer, cam);           // only matters for layering
        Reference2.Render(renderer, cam);       // Things get put on the screen one at a time so the last one will be on the very top
                                                // Things very first are the bottom, think about the BG when do we do that
                                                // very first thing

        SDL_RenderPresent(renderer); // render present
    }
    // close before stopping
    CloseALL(renderer, window);
    return 0;
}
```
https://github.com/user-attachments/assets/ddaa0977-30cd-4c0b-badd-e8756a8f0027

