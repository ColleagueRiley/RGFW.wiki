<p align="center">
  <img src="https://private-user-images.githubusercontent.com/50218871/351411426-b01a0941-530f-4e7e-a409-2be07edbd412.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjI4NjMzMDAsIm5iZiI6MTcyMjg2MzAwMCwicGF0aCI6Ii81MDIxODg3MS8zNTE0MTE0MjYtYjAxYTA5NDEtNTMwZi00ZTdlLWE0MDktMmJlMDdlZGJkNDEyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDA4MDUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwODA1VDEzMDMyMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU3YmY2ZDFjMTMwYzdhMjI3OTM5NzJhMzRiMTFjOWUzZmZlMzFhNmVhOTMxZjg4NTM1YjdjMmMwMmNkYzc4ODcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.7Gghn6i5ov3JxF6g50ELgyqKlKV0qoy749o6IRXOgAA" />
</p>

RGFW and GLFW are both multi-platform libraries for creating and managing windows.
Since RGFW is made as an alternative to GLFW, it seems appropriate to make a comparison of the two.

This should be a good resource for deciding which library you want to use.

# Table of Content
* [Introducing RGFW & GLFW](https://gist.github.com/ColleagueRiley/dd9a5807a353cd7e6b73d230a8c841de#introducing-rgfw--glfw)
* [Design comparison](https://gist.github.com/ColleagueRiley/dd9a5807a353cd7e6b73d230a8c841de#design-comparison)
* [Feature comparison](https://gist.github.com/ColleagueRiley/dd9a5807a353cd7e6b73d230a8c841de#feature-comparison)
* [Final notes](https://gist.github.com/ColleagueRiley/dd9a5807a353cd7e6b73d230a8c841de#final-notes)

# Introducing RGFW & GLFW

(Note: I will only be including official features directly from the respective repositories)

RGFW is a lightweight, single-header, cross-platform window abstraction library. It supports X11, Windows (XP+), macOS, and HTML5. It also allows you to load a graphics context for OpenGL, Vulkan, DirectX, or buffer/software rendering.

GLFW is a cross-platform window abstraction library. It supports X11, Wayland, Windows (7+), and macOS. It also allows you to load a graphics context for OpenGL or Vulkan.

# Design Comparison

RGFW is designed to be flexible, supporting many different paradigms and methods for achieving certain tasks. For example, RGFW's events can be handled using [functions](https://github.com/ColleagueRiley/RGFW/blob/main/examples/basic/main.c) (`isPressed`), [callbacks](https://github.com/ColleagueRiley/RGFW/blob/main/examples/basic/main.c) (`RGFW_setMousePosCallback`), or [an event loop](https://github.com/ColleagueRiley/RGFW/blob/main/examples/events/main.c) (`while (RGFW_window_shouldClose(win) == 0)`).

GLFW, on the other hand, mostly handles events via callbacks. This is less flexible, and you may have to work around GLFW instead of with GLFW, depending on what you want to do.

RGFW is also designed to be portable and lightweight, using a less complicated design philosophy with few internal abstractions. GLFW, however, has a more abstract design philosophy, focusing on functional programming and loading functions inside objects of C structures. This makes GLFW's source code significantly larger.

There is a [GitHub repository that builds GLFW into a single-header library](https://github.com/SasLuca/glfw-single-header/blob/master/example/glfw.h). The output cannot be viewed directly on GitHub because it is ~10 MB. RGFW, on the other hand, can be viewed on GitHub because it is only ~280 KB.

# Feature Comparison

| Feature                    | RGFW                       | GLFW                      |
|----------------------------|----------------------------|---------------------------|
| .o size (avg)              | 46 KB                      | 280 KB                    |
| .so size (avg)             | 94 KB                      | 433 KB                    |
| .h size                    | 283 KB                     | 256 KB                    |
| Memory usage (Linux)       | ~40 MiB                    | 55.9 MiB                  |
| FPS counter                | ✓                          | X                         |
| Multi-threading            | ✓                          | X                         |
| Drag and drop (input)      | ✓                          | ✓                         |
| Drag and drop (output)     | X                          | X                         |
| Joystick input             | ✓                          | ✓                         |
| Live window struct         | ✓                          | X                         |
| Event pipeline (dynamic)   | ✓                          | X                         |
| Multi-buffering            | ✓                          | ✓                         |
| Set icon based on bitmap   | ✓                          | ✓                         |
| Clipboard I/O              | ✓                          | ✓                         |
| Multi-window support       | ✓                          | ✓                         |
| Hide/show mouse            | ✓                          | ✓                         |
| No resize window           | ✓                          | ✓                         |
| No border window           | ✓                          | X                         |
| Transparent window         | ✓                          | ✓                         |
| Key strings                | ✓                          | ✓                         |
| Custom cursors             | ✓                          | ✓                         |
| Wayland                    | ~(experimental or XWayland)| ~(experimental or XWayland)|
| OpenGL                     | ✓                          | ✓                         |
| Vulkan                     | ✓                          | ✓                         |
| OpenGL ES                  | ✓                          | ✓                         |
| EGL                        | ✓                          | ✓                         |
| OSMesa                     | ✓                          | ✓                         |
| Metal                      | ✓                          | ✓                         |
| DirectX                    | ✓                          | X                         |

# Final Notes

Although RGFW is significantly more lightweight than GLFW, that doesn’t mean you should use it over GLFW. Ultimately, the choice is up to you. RGFW is more lightweight but RGFW is also newer and has a tiny community. So there's less support and it hasn't yet been tested in a production-ready project.