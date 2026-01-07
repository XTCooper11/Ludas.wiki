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

## Rendering
```cpp 
void SetTexturePNG(SDL_Renderer* renderer, const char* file)
```
Allows you to send in the renderer and the path to your **png** file it will set the texture of a object with that picture and automatically set the width and height of the object use >> ```player.SetTexturePNG(renderer, "player.png");```

