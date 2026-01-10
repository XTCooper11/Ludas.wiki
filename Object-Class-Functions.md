# Object Class Functions

## State
```cpp 
void UpdateState(float deltaTime)
```
Takes the delta time and calculates the **BASIC PHYSICS** for its object, best use >> ```player.UpdateState(GetDeltaTime());```

```cpp 
std::string GetCurrentState()
```
Returns a string of the current state of any given object use like >> ```LudasOUT(player.GetCurrentState());``` << gives all variables listed
```cpp
void PushObject(float xforce, float yforce)
```
Allows you to push any active object, doesnt have to have physics >> ```player.PushObject(1,0)``` will push the player 1 on the x axis
```cpp
void FullUpdate(SDL_Renderer* renderer)
```
Takes the renderer and calculates a objects physics then prepares it for rendering

## Rendering
```cpp 
void SetTexture(SDL_Renderer* renderer, const char* file)
```
Sets the texture of any Object with automatically setting the width and height. Supports: AVIF,BMP,GIF,ICO,JPG,JXL,LBM,PCX,PNG,PNM,QOI,SVG,TGA,TIFF,WEBP,XCF,XPM,XV
```cpp
void Render(SDL_Renderer* renderer, const Camera& cam)
```
Takes the renderer and slaps the object down (use in the main game rendering loop) >> ```player.Render(renderer);``` Takes the camera it needs to render to, very important for those using the Camera system.

## Input
```cpp
void HandleWASD(float speed)
```
This will take in a speed and automatically change the position of the object detecting from WASD. Use this in the main game loop. ```player.HandleWASD(4);``` and the player controls are handled for you.
```cpp
void HandleArrows(float speed)
```
This will take in a speed and automatically change the position of the object detecting from the arrow keys. Use this in the main game loop. ```player.HandleArrows(4);``` and the player controls are handled for you.
```cpp
void HandleALLInput(float speed)
```
Takes the speed and checks WASD and the arrow keys to move the object for you. ```player.HandleALLInput(4);```
