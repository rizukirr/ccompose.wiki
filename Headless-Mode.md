# Headless Mode

ccompose can be built without the raylib backend. This is useful for CI, unit tests, layout-only tools, layout benchmarks, or any environment without a display.

## Building headless

```bash
cmake -S . -B build -DCCOMPOSE_BACKEND_RAYLIB=OFF
cmake --build build
```

This:

- defines `CCOMPOSE_NO_BACKEND` on the `ccompose` target (public, so it propagates to consumers)
- skips the `ccompose_demo` executable
- does not link against `raylib`

The headless library compiles from the same `src/ccompose.c` — the backend code is `#ifdef`'d out.

> **Tip.** The project builds a separate `ccompose_headless` static library target even when the raylib backend is on, so the smoke test always runs in headless mode regardless of how you configured the top-level build. If you're writing tests, link them against `ccompose_headless` too.

## What changes at runtime

| Function | Raylib backend | Headless |
| --- | --- | --- |
| `CC_SetWindow` | sets window size/title | no-op |
| `CC_SetWindowFlags` | sets raylib flags | no-op |
| `CC_SetBackground` | sets clear color (drawn each frame) | stores the value (no draw) |
| `CC_LoadFont` | loads font, returns slot id | always returns `-1` |
| `CC_InitFont` | sets global font id + default size | **works** — no font loads, but both values flow into emitted text commands |
| `CC_GetGlobalFontId` | returns configured id | returns configured id (`0` unless `CC_InitFont` set one) |
| `CC_GetGlobalFontSize` | returns configured size | returns configured size (defaults to `16`) |
| `CC_SetGlobalFontColor` | stores global text color | stores the value (still flows into emitted text commands) |
| `CC_GetGlobalFontColor` | returns stored color | returns stored color (defaults to white) |
| `CC_Running` | `!WindowShouldClose()` | always `true` |
| `CC_Begin` | reads mouse/keyboard/wheel into Clay | just calls `Clay_BeginLayout()` |
| `CC_End` | renders via Clay_Raylib_Render | returns commands without drawing |
| `CC__MousePressedThisFrame` | `IsMouseButtonPressed(LEFT)` | always `false` |
| `LinearProgress` | lays out a track and fill, infinite mode animates off `GetTime()` | **works** — same layout and rectangle commands, clock fixed at `0` so an infinite bar shows only its track |
| `CircularProgress` | paints a ring with raylib | reserves its `.size` square, draws nothing |
| `CC_SetViewport` | overridden by `CC_Begin` from window size | **used** — drives Clay's layout dimensions |

Because `CC_Running()` always returns `true` in headless mode, **your code has to break out of the loop itself** — or run a single frame with no loop at all.

> **Why the value-storing entries above matter.** Clay is just a layout engine — it always emits the configured colors and font ids into the `CC_RenderCommandArray` returned by `CC_End()`, regardless of whether anything draws them. Tests can call `CC_SetGlobalFontColor()` / `CC_SetBackground()` and then inspect the emitted commands' `.config->textColor` / clear color exactly as if a renderer were attached.

## Minimal headless program

```c
#include "ccompose.h"
#include <assert.h>

int main(void) {
    CC_SetViewport(800.0f, 600.0f);   // required — no window to read size from
    CC_Init();

    CC_Begin();
    Column("Root",
           .layout = { .sizing = { Grow(), Grow() }, .padding = PadAll(8) },
           .backgroundColor = Color(24, 24, 24, 255)) {
        Text("headless",
             .textColor = Color(255,255,255,255),
             .fontSize  = 16);
    }
    CC_RenderCommandArray commands = CC_End();

    // Inspect commands — they describe the layout even though nothing was drawn.
    int rects = 0, texts = 0;
    for (int32_t i = 0; i < commands.length; ++i) {
        CC_RenderCommand *cmd = Clay_RenderCommandArray_Get(&commands, i);
        if (cmd->commandType == CLAY_RENDER_COMMAND_TYPE_RECTANGLE) ++rects;
        if (cmd->commandType == CLAY_RENDER_COMMAND_TYPE_TEXT)      ++texts;
    }
    assert(rects >= 1);
    assert(texts >= 1);

    CC_Shutdown();
    return 0;
}
```

## Text measurement in headless

When the raylib backend is disabled, there's no `Raylib_MeasureText` callback to install. ccompose wires up a simple fallback that approximates width from `font_size * 0.5 * char_count` (with `font_size` defaulting to `14.0` when `.fontSize` is `0`). This is *not* accurate — it's enough to make layout deterministic for tests but won't match pixel-perfect rendered width.

If you need accurate measurement in headless mode (e.g. snapshot tests against rendered baselines), install your own measure function after `CC_Init()`:

```c
static Clay_Dimensions my_measure(Clay_StringSlice text,
                                  Clay_TextElementConfig *cfg,
                                  void *user) {
    // ... your own font metrics ...
    return (Clay_Dimensions){ width, height };
}

CC_Init();
Clay_SetMeasureTextFunction(my_measure, NULL);
```

## Pointer input in tests

Since the raylib backend isn't providing mouse state, `CC_Begin()` doesn't touch the pointer. To drive hover/click tests, call `Clay_SetPointerState()` directly between `CC_Init` and `CC_Begin`:

```c
CC_Init();

// First frame — just to establish layout
CC_Begin();
build_ui();
CC_End();

// Push the mouse cursor over "Save" and click
Clay_SetPointerState((Clay_Vector2){ 100.0f, 200.0f }, /*is_down=*/true);

// Second frame — now CC_Hovered("Save") will be true
CC_Begin();
build_ui();
assert(CC_Hovered("Save"));    // ✓
CC_End();
```

Note: `CC_Clicked` is still `false` in headless mode because `CC__MousePressedThisFrame()` returns a hard `false` — it's backed by `IsMouseButtonPressed` which only exists in the raylib backend. If you need to drive click tests, either check `Clay_PointerOver(CLAY_ID(...)) && simulated_press_this_frame` yourself, or use `Clay_OnHover` with a pointer-data state check.

## CTest example

The project's own `tests/smoke_test.c` is a good reference. Registered in `CMakeLists.txt`:

```cmake
if(CCOMPOSE_BUILD_TESTS)
    enable_testing()

    add_library(ccompose_headless STATIC src/ccompose.c)
    target_compile_features(ccompose_headless PUBLIC c_std_${CCOMPOSE_C_STANDARD})
    target_include_directories(ccompose_headless PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>)
    target_compile_definitions(ccompose_headless PUBLIC CCOMPOSE_NO_BACKEND)

    add_executable(my_test tests/my_test.c)
    target_link_libraries(my_test PRIVATE ccompose_headless)
    add_test(NAME my_test COMMAND my_test)
endif()
```

Run with `ctest --test-dir build --output-on-failure`.

## Why have this at all?

- **CI without a GPU.** Headless builds compile and test on any Linux runner without X11/GL dependencies.
- **Layout benchmarks.** Measuring Clay's layout cost without the raylib draw loop.
- **Golden tests.** Snapshot the `CC_RenderCommandArray` for a given UI state and diff it on every commit.
- **Embedding layout into a larger engine.** If you want Clay's layout but not raylib's rendering — integrate your own renderer and iterate the returned command array yourself.
