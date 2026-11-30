# ccompose

**ccompose** is a small C11 wrapper around [Clay](https://github.com/nicbarker/clay) that gives Clay's immediate-mode layout engine a Jetpack-Compose-shaped, declarative block syntax. It ships with an optional bundled [raylib](https://www.raylib.com/) rendering backend.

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

> **Status: 0.x (current release: `v0.1.5`).** Clay itself is stable; ccompose's own surface (macros, lifecycle helpers, build layout) may still shift between 0.x releases. Pin the tag or commit you depend on.

## Key ideas

- **No hidden state.** Every container macro (`Column`, `Row`, `Box`, `Button`) opens a real Clay element. Every field you set is a designated initializer on Clay's own `Clay_ElementDeclaration` — no wrapper struct, no field renaming. The one default on top is `Button`, which lowers its background alpha while hovered or pressed.
- **Scoped blocks.** Containers are a single-iteration `for` loop under the hood, so `Column(...) { ... }` reads like Compose/JSX but compiles as plain C11.
- **Optional backend.** The raylib renderer is bundled and selected by default; build with `-DCCOMPOSE_BACKEND_RAYLIB=OFF` for headless / CI / tests.
- **Zero per-frame allocation.** Clay owns the layout arena; ccompose adds no additional allocations after `CC_Init()`.

## Navigation

### Getting started
- **[Getting Started](Getting-Started)**: build, run the demo, first program
- **[Building](Building)**: per-platform builds, cross-compiling, headless, CMake options, using ccompose in your project
- **[Web (WASM)](Web)**: Emscripten build, `CC_RUN_LOOP`, link flags, assets
- **[Lifecycle](Lifecycle)**: `CC_Init`, the frame loop, fonts, window configuration
- **[Architecture](Architecture)**: how ccompose, Clay, and raylib fit together

### Building UI
- **[Containers](Containers)**: `Column`, `Row`, `Box`, `Element` and the control-flow rules
- **[Text](Text)**: the `Text` macro, font loading, global color, wrap & alignment
- **[Images](Images)**: `Image`, `CC_ImageRef`, scale modes, rounded corners, texture loading
- **[Layout](Layout)**: sizing (`Fit` / `Grow` / `Fixed` / `Percent`), padding, child gap, alignment
- **[Spacer & Divider](Spacer-and-Divider)**: auto-id flexible spacers and rule lines
- **[Progress](Progress)**: `LinearProgress` and `CircularProgress`, with a value or animated
- **[Styling](Styling)**: background, corner radius, borders, shadows, aspect ratio
- **[Interaction](Interaction)**: `Button` with default hover and press feedback, `CC_Hovered`, `CC_Clicked`
- **[Floating](Floating)**: tooltips, modals, anchored overlays
- **[Scroll & Clip](Scroll)**: `CC_Scroll`, drag + wheel input, `.clip` viewports
- **[Custom Drawing](Custom-Drawing)**: escape hatch for arbitrary raylib draw calls inside the layout
- **[Transitions](Transitions)**: `DefineTransition`, slide/fade presets, easing functions

### Reference
- **[API Reference](API-Reference)**: every public macro, function, type and constant on one page
- **[Raylib Integration](Raylib-Integration)**: mixing raw raylib calls with ccompose
- **[Headless Mode](Headless-Mode)**: `CCOMPOSE_NO_BACKEND`, CI & test patterns
- **[Troubleshooting](Troubleshooting)**: common build & runtime mistakes

## Minimum viable program

One container, one text leaf, default raylib font, no custom flags:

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

See [Getting Started](Getting-Started) for the CMake commands and [Building](Building) for platform notes.
