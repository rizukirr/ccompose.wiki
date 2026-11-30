# Lifecycle

ccompose bundles a raylib window, a Clay arena, and a default text-measure function behind a small set of lifecycle calls. This page covers everything from startup to shutdown.

## The shape of a ccompose program

```c
static void frame(void) {
    CC_Begin();
    Column("Root", ...) { /* ... */ }
    CC_End();
}

int main(void) {
    CC_SetWindow(w, h, title);   // optional, before CC_Init
    CC_Init();                    // once at startup
    CC_RUN_LOOP(frame);           // portable native + web main loop
    CC_Shutdown();                // optional — also runs via atexit()
}
```

You don't *have* to call `CC_Shutdown()` — it's registered with `atexit()` inside `CC_Init()`. Call it explicitly if you need deterministic teardown order (e.g. before destroying app-level state that the Clay error handler might touch).

The hand-rolled equivalent is a plain `while (CC_Running()) { CC_Begin(); ...; CC_End(); }`; see [`CC_RUN_LOOP`](#cc_run_loopframe_fn) below for why the macro is preferred (Emscripten / web builds need a different shape that the macro hides).

## Lifecycle functions

### `void CC_Init(void)`

Idempotent: safe to call multiple times, first call does the real work. It will:

1. Create the raylib window using the size, title, and flags set with `CC_SetWindow` / `CC_SetWindowFlags`.
2. Load the default raylib font into slot 0.
3. Allocate Clay's arena via `Clay_MinMemorySize()`.
4. Call `Clay_Initialize` with the stored viewport and error handler.
5. Install `Raylib_MeasureText` as Clay's text-measure function.
6. Register `CC_Shutdown` with `atexit()`.

Window-related setters (`CC_SetWindow`, `CC_SetWindowFlags`) and `CC_SetErrorHandler` are read by `CC_Init()` and have no effect once initialization is done. To change the window mid-session, call raylib's `SetWindowSize()` / `SetWindowTitle()` directly. `CC_SetBackground` is different — it stores into a static read by every `CC_End()`, so it takes effect on the next presented frame.

### `void CC_Shutdown(void)`

Unloads custom fonts, closes the raylib window, and frees the Clay arena. Safe to call multiple times and safe to call after `CC_Init()` has never been called.

### `bool CC_Running(void)`

Returns `!WindowShouldClose()` in the raylib backend — use it as your main-loop condition. In [headless mode](Headless-Mode) it always returns `true`, so your code must break out of the loop itself.

#### Quitting

`WindowShouldClose()` becomes true when the user clicks the window's close button or presses raylib's exit key, which is `ESC` by default. ccompose has no quit API of its own. Use raylib directly:

```c
SetExitKey(KEY_NULL);           // after CC_Init(): ESC no longer quits
                                // or SetExitKey(KEY_Q) to pick another key

bool quit = false;
while (CC_Running() && !quit) {
    CC_Begin();
    Column("Root", .layout = { .sizing = { Grow(), Grow() } }) {
        if (CC_Clicked("Quit")) quit = true;
        Button("Quit", .layout = { .padding = PadAll(12) }) {
            Text("Quit", .fontSize = 16);
        }
    }
    CC_End();
}
```

`SetExitKey` and `KEY_*` come from raylib, which `ccompose.h` includes when the raylib backend is on. Call `SetExitKey` after `CC_Init()`, because the window doesn't exist before that. For keyboard shortcuts, call raylib's `IsKeyPressed(KEY_...)` inside the frame. Under [Web (WASM)](Web), `CC_RUN_LOOP` hands the loop to the browser, so a `quit` flag has no effect: the page keeps running until the tab closes.

### `void CC_Begin(void)`

Starts a new frame. Reads raylib's input state (window size, mouse position, mouse button, scroll wheel, frame time), forwards it into Clay via `Clay_SetLayoutDimensions` / `Clay_SetPointerState` / `Clay_UpdateScrollContainers`, then calls `Clay_BeginLayout()`. After this, container and text macros record into Clay's layout.

If `CC_Init()` hasn't been called yet, `CC_Begin` calls it for you.

### `CC_RenderCommandArray CC_End(void)`

Ends the current frame. Calls `Clay_EndLayout(GetFrameTime())`, then:

1. `BeginDrawing()`
2. `ClearBackground(...)` with the color set by `CC_SetBackground`
3. `Clay_Raylib_Render(commands, fonts)`
4. `EndDrawing()`

Returns the same command array Clay emitted, in case you want to inspect or post-process it — by the time you see the return value the frame has already been drawn. In headless mode the draw steps are skipped and the commands are returned as-is.

### `CC_RUN_LOOP(frame_fn)`

Portable main-loop macro. The `frame_fn` is a `void(void)` function that calls `CC_Begin()` → builds the UI → calls `CC_End()`. The macro picks the right loop shape for the current target:

- **Native (default).** Expands to `while (CC_Running()) frame_fn();` — `CC_Running()` calls raylib's `WindowShouldClose()`, so the loop exits when the user closes the window.
- **Emscripten / web (`__EMSCRIPTEN__` defined).** Expands to `emscripten_set_main_loop(frame_fn, 0, 1)` — hands the frame function to the browser's event loop. A plain `while` loop would hang the tab.

```c
static void frame(void) {
    CC_Begin();
    Column("Root", .layout = { .sizing = { Grow(), Grow() } }) {
        Text("hello", .fontSize = 24);
    }
    CC_End();
}

int main(void) {
    CC_SetWindow(800, 600, "demo");
    CC_Init();
    CC_RUN_LOOP(frame);
    CC_Shutdown();
}
```

The frame function takes no arguments. Pass shared state through a file-scope pointer or static; see `examples/demo.c` for the pattern.

## Window configuration

All of these apply to the **next** `CC_Init()` call. Calling them after `CC_Init()` does nothing useful — to change the window mid-session, call raylib's `SetWindowSize()` / `SetWindowTitle()` directly.

### `void CC_SetWindow(int width, int height, const char *title)`

Set the window size and title. Default: `800 × 600`, title `"ccompose"`. `title` pointer must outlive the call; passing `NULL` leaves the previous title unchanged.

### `void CC_SetWindowFlags(unsigned int raylib_flags)`

Set raylib's window flags. Default: `FLAG_WINDOW_RESIZABLE | FLAG_MSAA_4X_HINT | FLAG_VSYNC_HINT`. Useful additions: `FLAG_WINDOW_HIGHDPI`, `FLAG_WINDOW_UNDECORATED`, `FLAG_FULLSCREEN_MODE`.

```c
CC_SetWindowFlags(FLAG_WINDOW_RESIZABLE |
                  FLAG_WINDOW_HIGHDPI |
                  FLAG_MSAA_4X_HINT |
                  FLAG_VSYNC_HINT);
```

### `void CC_SetBackground(CC_Color color)`

Sets the clear color used by `CC_End()`. Unlike the window options, this applies on every frame from now on — call it again at any time to change it.

## Error handling

### `void CC_SetErrorHandler(void (*handler)(CC_ErrorData))`

Install a custom Clay error handler. If unset, ccompose prints the error text to `stderr`. Must be called **before** `CC_Init()` — Clay bakes the handler into its state during initialization.

```c
static void my_error_handler(CC_ErrorData err) {
    fprintf(stderr, "clay error: %.*s\n",
            (int)err.errorText.length, err.errorText.chars);
}

int main(void) {
    CC_SetErrorHandler(my_error_handler);
    CC_Init();
    // ...
}
```

Common errors you'll see in development:

- `CLAY_ERROR_TYPE_UNBALANCED_OPEN_CLOSE` — a container block exited without closing. Most often caused by `break`/`return` inside a `Column`/`Row`/`Box`/`Button` block. See [Troubleshooting](Troubleshooting).
- `CLAY_ERROR_TYPE_ELEMENTS_CAPACITY_EXCEEDED` — you have more elements than Clay's arena can hold. Increase via `Clay_SetMaxElementCount()` after `CC_Init()`.
- `CLAY_ERROR_TYPE_TEXT_MEASUREMENT_CAPACITY_EXCEEDED` — similar, for text. `Clay_SetMaxMeasureTextCacheWordCount()`.

## Fonts

Slot 0 is always the raylib default font. Custom fonts go into slots 1 to 15, so you can load up to 15 of them. `CC_LoadFont` returns `-1` when the table is full, when the file fails to load, or when it is called before `CC_Init()`.

### `int CC_LoadFont(const char *path, int base_size)`

Load a font file and return its slot id, or `-1` on failure. Must be called **after** `CC_Init()` so raylib has an active GL context.

```c
int FONT_UI = CC_LoadFont("resources/Inter-Regular.ttf", 16);
if (FONT_UI < 0) FONT_UI = 0;   // fall back to default font

Text("Status",
     .fontId    = FONT_UI,
     .fontSize  = 16,
     .textColor = Color(220, 220, 220, 255));
```

Loaded fonts are unloaded automatically by `CC_Shutdown()`. In headless mode this function always returns `-1`.

### `int CC_InitFont(int fontId, int base_size)`

Makes an already-loaded font the **global default**, and sets the global default text size. `Text()` calls that omit `.fontId` (or pass `.fontId = 0`) use this global id instead of raylib's default font; calls that omit `.fontSize` use `base_size`.

Pass a `fontId` returned by `CC_LoadFont` (or `0` for the raylib default font). Returns `fontId`, or `-1` if that id was never handed out by `CC_LoadFont` — in which case both globals are left unchanged. `base_size <= 0` leaves the global size unchanged; it starts at `CC_DEFAULT_FONT_SIZE` (`16`).

```c
int FONT_BODY = CC_LoadFont("resources/Inter-Regular.ttf", 28);
CC_InitFont(FONT_BODY, 16);
int FONT_MONO = CC_LoadFont("resources/RobotoMono-Medium.ttf", 14);

Text("Uses global font and size", .textColor = Color(220,220,220,255));
Text("Manual override",  .fontId   = FONT_MONO, .fontSize = 14,
                          .textColor = Color(220,220,220,255));
```

Note that `CC_LoadFont`'s `base_size` is the rasterization size of the glyph atlas, while `CC_InitFont`'s is the size text renders at by default. They are usually different — rasterize at 96 for a crisp hero heading, but still default body text to 16.

Unlike the rest of the font API, this one works in headless mode: the id and size flow into emitted text render commands either way. Only the bounds check differs — no fonts are ever loaded there, so any id Clay's `uint16_t fontId` field can carry is accepted.

> **Replaced `CC_LoadGlobalFont(path, base_size)`**, which loaded a file *and* set the global default, so a font already loaded by `CC_LoadFont` could not become the global one without burning a second slot. Migration:
>
> ```c
> - CC_LoadGlobalFont("resources/Inter-Regular.ttf", 28);
> + CC_InitFont(CC_LoadFont("resources/Inter-Regular.ttf", 28), 16);
> ```
>
> Pass the size you want text to *render* at as the second argument, not the rasterization size you passed to `CC_LoadFont`.

### `int CC_GetGlobalFontId(void)`

Returns the currently configured global font id (default: `0`).

### `int CC_GetGlobalFontSize(void)`

Returns the currently configured global text size (default: `CC_DEFAULT_FONT_SIZE`, `16`).

### `int CC_SetGlobalFontColor(CC_Color color)`

Sets the **global text color** used by every `Text()` element. Defaults to `ColorHex(0xFFFFFF)` (opaque white).

```c
CC_SetGlobalFontColor(ColorHex(0xDCDCDC));
// or:
CC_SetGlobalFontColor((CC_Color){220, 220, 220, 255});

Text("Status", .fontSize = 16);   // renders with the global color
```

Per-call `.textColor` on `Text()` overrides this global. Use `CC_SetGlobalFontColor()` to set the project-wide default and skip passing `.textColor` on every call.

Returns `0`. Safe to call before or after `CC_Init()`. Works the same in headless mode — the value is stored and flows into emitted text render commands.

### `CC_Color CC_GetGlobalFontColor(void)`

Returns the currently configured global text color (default: `ColorHex(0xFFFFFF)`). Same behavior in both backends.

## Headless helpers

### `void CC_SetViewport(float width, float height)`

Sets the Clay viewport when there's no raylib window to read a size from. In the raylib backend this is a no-op — `CC_Begin()` overwrites the viewport from `GetScreenWidth()`/`GetScreenHeight()` every frame. Useful in tests to give Clay a deterministic frame size without opening a window.

```c
CC_SetViewport(400.0f, 300.0f);
CC_Init();
```

See [Headless Mode](Headless-Mode) for full CI/test patterns.

## Bypassing the lifecycle entirely

If you outgrow this lifecycle — custom arena, multiple Clay contexts, a non-raylib renderer — ignore `CC_Init` / `CC_Begin` / `CC_End` entirely and call `Clay_Initialize` / `Clay_BeginLayout` / `Clay_EndLayout` yourself. Every element macro in `ccompose.h` works identically regardless of how Clay was set up, because they only touch Clay's open/close API.
