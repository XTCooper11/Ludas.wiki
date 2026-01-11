# Fonts

Fonts (at least compatible with Ludas) are .ttf files. ttf means "TrueType Font" this is the standard for fonts.

## Where to get fonts
Fonts can be found in lots of places and even made custom. My go to is [Google Fonts](https://fonts.google.com/) but there are lots of other platforms.
- [DaFont](https://www.dafont.com/)
- [Urban Fonts](https://urbanfonts.com/)
- [Font Space](https://www.fontspace.com/)

## How to bring into Ludas

#### FIRST you must have the .ttf in your source folder where your .cpp files can use it

Then simply bring it in to Ludas with this. Make sure to do this before you try and use the font.
```cpp
TTF_Font* Font = TTF_OpenFont("example.ttf", 28);
```
The first condition is the path to the font. the second is the "Point Size" which is the size of the font when using it.

Some error checking
```cpp
    if (!Font) {
        LudasOUT("Font not found! Make sure example.ttf is in the folder.");
        return -1;
    }
```
Error checking isnt required but recommended.

### Closing the font (IMPORTANT)
You need to close the fonts you opened at the very end after the loop has closed.
```cpp
TTF_CloseFont(vcrFont);
```
will close your font, use this before using ```CloseALL(renderer,window);'```

> You can have multiple fonts as long as the variable number is different.
```cpp
    TTF_Font* Font = TTF_OpenFont("VCR_OSD_MONO.ttf", 28);
    TTF_Font* FontBig = TTF_OpenFont("VCR_OSD_MONO.ttf", 32);
```
Even just for different sizes.