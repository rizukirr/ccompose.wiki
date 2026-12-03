# ccompose

> [!warning]
> This wiki is not maintained anymore, already moved to our official [website](https://rizukirr.github.io/ccompose-web)


ccompose is a C11 wrapper around [Clay](https://github.com/nicbarker/clay) that adds declarative blocks inspired by Jetpack Compose to Clay's immediate-mode layout engine. It includes an optional [raylib](https://www.raylib.com/) rendering backend.

```c
#include "ccompose.h"

int main(void) {
    CC_SetWindow(960, 640, "Hello");
    CC_Init();
    while (CC_Running()) {
        CC_Begin();
        Column("Root",
               .layout = { .sizing = { Grow(), Grow() },
                           .padding = PadAll(24),
                           .childAlignment = { .x = AlignXCenter(),
                                               .y = AlignYCenter() } },
               .backgroundColor = Color(18, 18, 20, 255)) {
            Text("Hello, ccompose!",
                 .textColor = Color(255, 255, 255, 255),
                 .fontSize  = 32);
        }
        CC_End();
    }
    CC_Shutdown();
    return 0;
}
```

> ccompose is at `v0.1.5`. Its macros, lifecycle helpers, and build layout may change between 0.x releases. Pin the tag or commit you depend on.

## Key ideas

- Every container macro (`Column`, `Row`, `Box`, `Button`) opens a Clay element. Fields map directly to `Clay_ElementDeclaration`. `Button` also lowers its background alpha while hovered or pressed.
- Containers use a single-iteration `for` loop, so `Column(...) { ... }` compiles as C11.
- The raylib backend is enabled by default. Use `-DCCOMPOSE_BACKEND_RAYLIB=OFF` for headless builds, CI, and tests.
- Clay owns the layout arena. ccompose adds no allocations after `CC_Init()`.

## Navigation

### Getting started

- [Getting started](Getting-Started): build, run the demo, first program
- [Building](Building): per-platform builds, cross-compiling, headless, CMake options, using ccompose in your project
- [Web (WASM)](Web): Emscripten build, `CC_RUN_LOOP`, link flags, assets
- [Lifecycle](Lifecycle): `CC_Init`, the frame loop, fonts, window configuration
- [Architecture](Architecture): how ccompose, Clay, and raylib fit together

### Building UI

- [Containers](Containers): `Column`, `Row`, `Box`, `Element` and the control-flow rules
- [Text](Text): the `Text` macro, font loading, global color, wrap & alignment
- [Images](Images): `Image`, `CC_ImageRef`, scale modes, rounded corners, texture loading
- [Layout](Layout): sizing (`Fit` / `Grow` / `Fixed` / `Percent`), padding, child gap, alignment
- [Spacer and divider](Spacer-and-Divider): auto-id flexible spacers and rule lines
- [Progress](Progress): `LinearProgress` and `CircularProgress`, with a value or animated
- [Styling](Styling): background, corner radius, borders, shadows, aspect ratio
- [Interaction](Interaction): `Button` with default hover and press feedback, `CC_Hovered`, `CC_Clicked`
- [Floating](Floating): tooltips, modals, anchored overlays
- [Scroll and clip](Scroll): `CC_Scroll`, drag + wheel input, `.clip` viewports
- [Custom drawing](Custom-Drawing): escape hatch for arbitrary raylib draw calls inside the layout
- [Transitions](Transitions): `DefineTransition`, slide/fade presets, easing functions

### Reference

- [API reference](API-Reference): every public macro, function, type and constant on one page
- [raylib integration](Raylib-Integration): mixing raw raylib calls with ccompose
- [Headless mode](Headless-Mode): `CCOMPOSE_NO_BACKEND`, CI & test patterns
- [Troubleshooting](Troubleshooting): common build & runtime mistakes

## Minimum viable program

This program opens a window and draws text with raylib's default font:

```c
CC_SetWindow(800, 600, "hi");
CC_Init();
while (CC_Running()) {
    CC_Begin();
    Column("Root",
           .layout = { .sizing = { Grow(), Grow() },
                       .childAlignment = { .x = AlignXCenter(),
                                           .y = AlignYCenter() } }) {
        Text("hi", .textColor = Color(255,255,255,255), .fontSize = 48);
    }
    CC_End();
}
CC_Shutdown();
```

See [Getting started](Getting-Started) for the CMake commands and [Building](Building) for platform notes.
