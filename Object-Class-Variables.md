# Object Class Variables
##Positions (All Floats)
- xcord - default 0: the x position of the object
- ycord - default 0: the y position of the object
- w - default 50: the width of the object
- h - default 50: the height of the object
- scale - default 1: the scale of the object
- angle - default 0: used to tell the rotation of the object, update it to spin a object in place

## Looks
- texture - default NULL: How the object will appear as a 2D image > **CHANGE THE TEXTURE THERE WILL BE UNINTEDNED CONSEQUENCES IF LEFT NULL AND CAN NOT JUST BE SET TO A IMAGE USE THE "SetTexturePNG()" FUNCTION FOR PNG'S**
- color - default { 255,255,255,255 }: This is a 4 int array used to describe the RGBA of a object
- flip - default SDL_FLIP_NONE: This will tell SDL3 to flip the image in rendering or not you can set it to ```SDL_FLIP_VERTICAL``` or ```SDL_FLIP_HORIZONTAL```

## State
- isActive - default true: This tell the renderer and physics that this object is being used
- affectPhysics - default false: will stop the Physics if you call its physics to update
- hasCollider - default false" by default objects have no colliders and will be ignored when checking colliders.
- isStatic - default false: Static objects wont move when collided with, non static items will be pushed. Turn this to true for floors, walls, obstacles, etc.

## Physics (All Floats)
- xvel - default 0: The amount of force applied by the physics process in the x to a object can be set to default to always push something in one direction
- yvel - default 0: The amount of force applied by the physics process in the y to a object can be set to default to always push something in one direction
- gravity - default 98.f: Applied to objects to pull them down similarly to well you guessed it gravity, 0 will turn gravity off
- collider - stores the collider box min's and max's (You probably dont need to interact with this ```UpdateCollider(Object& obj)``` will handle it)