# What Rendering API?

Your options: "auto", "opengl", "vulkan", "metal", "direct3d11", "software"

- "auto" - Tell Ludas and in return SDL3 to choose for you
- "opengl" - cross-platform and recommended for stability
- "vulkan" - cross-platform and recommended for performance (recommended by Me)
- "metal" - macOS only, The only Apple supported driver for macOS (Recommended by Apple for Apple)
- "direct3d11" - Windows only with very stable performance for Windows as its native
- "software" - uses the CPU for rendering so recommended by no one, unless you use it as a fall back