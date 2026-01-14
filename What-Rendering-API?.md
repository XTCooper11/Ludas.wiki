# What Rendering API?

The rendering API is what SDL3 (Ludas-Framework's backend) will use to render to the screen, this might not seem like a big decision but it will have an impact. OpenGL or Software are better for older devices, Vulkan for newer ones. Direct3D11 for Windows devices, Metal for macOS. There are a few options but if you decide to change later no worries just switch it in your `StartLudas` and everything will work the same. Keep in mind they **WILL** operate at different speeds but they also have different use cases.
>You can only develop with the ones you have, so for Mac you really only have 2 options Metal or Software. You *can* use OpenGL but it has been deprecated.

Your options: "auto", "opengl", "vulkan", "metal", "direct3d11", "software"

- "auto" - Tell Ludas and in return SDL3 to choose for you
- "opengl" - cross-platform and recommended for stability
- "vulkan" - cross-platform and recommended for performance (recommended by Me)
- "metal" - macOS only, The only Apple supported driver for macOS
- "direct3d11" - Windows only with very stable performance for Windows as its native
- "software" - uses the CPU for rendering, only recommend for devices that dont have GPUs.