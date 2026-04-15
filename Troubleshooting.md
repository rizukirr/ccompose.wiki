# Troubleshooting

Common build and runtime mistakes, with fixes.

## Compile errors

### `error: expected expression before '...'` inside a `Text("foo", ...)` call

`Text()` is a macro that requires a **string literal** — it computes the length at compile time via `sizeof`. Passing a `const char *` or `char[]` variable fails:

```c
const char *title = "Hello";
Text(title, .fontSize = 16, ...);     // ❌ compile error
```

Use `TextN` with an explicit length instead:

```c
TextN(title, (int)strlen(title),
      .fontSize = 16, .textColor = Color(255,255,255,255));
```

### `error: initializer element is not a constant expression` on an id

The container/button macros require a **string literal** for the id — they enforce this via C's literal-concatenation rule (`"" id ""`), which only works when `id` is itself a literal. These all fail:

```c
const char *name = "Save";
Button(name, ...);                    // ❌
char buf[16]; snprintf(buf, 16, "Item%d", i);
Column(buf, ...);                     // ❌
```

For runtime ids, use Clay's raw API directly with `CLAY_IDI("prefix", index)`:

```c
for (int i = 0; i < 10; ++i) {
    CLAY({ .id = CLAY_IDI("row", i),
           .layout = { ... },
           .backgroundColor = ... }) {
        Text("row", ...);
    }
}
```

### `undefined reference to CC__MousePressedThisFrame`

You're linking against something that doesn't include the ccompose implementation. Check that your target links to the `ccompose` (or `ccompose_headless`) library, not just including `ccompose.h`.

### `raylib.h: No such file or directory` in a headless build

ccompose only exposes `raylib.h` on the include path when the raylib backend is enabled. If you're building headless with `-DCCOMPOSE_BACKEND_RAYLIB=OFF`, remove `#include "raylib.h"` and any `raylib` calls from that TU — or split raylib-specific code out behind `#ifndef CCOMPOSE_NO_BACKEND`.

## Runtime / Clay errors

ccompose prints Clay error text to `stderr` by default (or calls your custom handler if you registered one with `CC_SetErrorHandler`). The most common ones:

### `CLAY_ERROR_TYPE_UNBALANCED_OPEN_CLOSE`

You opened more elements than you closed. Almost always caused by one of:

**`break` inside a container block.**

```c
Column("X") {
    if (fail) break;              // ❌ skips CC_CloseScope
    Text("ok", ...);
}
```

Use `continue` instead (it runs the for-loop's step clause, closing the element cleanly):

```c
Column("X") {
    if (fail) continue;           // ✅
    Text("ok", ...);
}
```

Or wrap the block in a helper function and `return`:

```c
static void build_maybe(bool fail) {
    Column("X") {
        if (fail) return;         // ✅ function return destroys scope
        Text("ok", ...);
    }
}
```

**`return` from inside a container block in a function that expects cleanup after.**

Same fix as above — the close step runs before the function returns, so this is actually fine. The problem is only with `break` and `goto` that jumps **out of** the loop without running the step clause.

**Container macro used as the unbraced body of an `if`.**

```c
if (show_sidebar) Column("Sidebar") { ... }   // ❌ scoping weirdness
```

Wrap in braces:

```c
if (show_sidebar) {
    Column("Sidebar") { ... }
}
```

### `An element with this ID was already previously declared during this layout`

You reused the same literal id for two different elements in the same frame. Clay requires ids to be globally unique per layout.

```c
// ❌ both Column and the Box inside PrayerCard use "Spacer"
Row("Toolbar") {
    Box("Spacer", .layout = { .sizing = { Grow(), Fit() } });
}
Column("PrayerCard") {
    Box("Spacer", .layout = { .sizing = { Fit(), Grow() } });
}
```

Fix — prefer an anonymous leaf when the element is pure layout filler:

```c
Row("Toolbar")      { HSpacer(); }
Column("PrayerCard") { VSpacer(); }
```

See [Spacer & Divider](Spacer-and-Divider). For named elements that legitimately repeat (list rows, buttons in a grid), fall back to Clay's `CLAY_IDI("row", i)` and raw `CLAY({ ... })` blocks — the ccompose macros only accept string literals.

### `CLAY_ERROR_TYPE_ELEMENTS_CAPACITY_EXCEEDED`

Clay's element pool is full. Raise the cap after `CC_Init()`:

```c
CC_Init();
Clay_SetMaxElementCount(16384);     // default is ~8192
```

The new limit takes effect on the next `CC_Begin`.

### `CLAY_ERROR_TYPE_TEXT_MEASUREMENT_CAPACITY_EXCEEDED`

Clay's text-measure cache is full. Raise that cap similarly:

```c
CC_Init();
Clay_SetMaxMeasureTextCacheWordCount(32768);
```

### `CLAY_ERROR_TYPE_FLOATING_CONTAINER_PARENT_NOT_FOUND`

A floating element set `.floating.attachTo = CLAY_ATTACH_TO_ELEMENT_WITH_ID` with a `.parentId` that doesn't match any element in the current frame. Make sure:

- The anchor element with that id is actually declared earlier in the layout.
- You're passing `CLAY_ID("name").id` (the hashed `uint32_t`), not the raw string `"name"`.

## Visual / interaction problems

### Hover / click lags by one frame

This is expected. Clay's pointer check runs against the **previous** frame's layout, so the first frame a new element is visible `CC_Hovered` / `CC_Clicked` return `false`. At 60+ FPS it's invisible. If you really need same-frame detection (e.g. for teleported elements), check the pointer position manually against the element's rect.

### `CC_Clicked` always returns false in tests

In headless mode, `CC__MousePressedThisFrame()` is a hard `false` — there's no raylib to read mouse buttons from. See [Headless Mode → Pointer input in tests](Headless-Mode#pointer-input-in-tests) for how to simulate clicks.

### A child paints outside its parent

Clay doesn't clip by default. Set `.clip = { .horizontal = true, .vertical = true }` on the parent if you want overflow hidden. See [Scroll & Clip](Scroll).

### Text doesn't wrap

Two possible causes:

1. The parent has `Fit()` sizing on the wrap axis. `Fit()` shrink-wraps around children — there's no bound for text to wrap against. Switch the parent to `Grow()` or `Fixed(px)`.
2. `.wrapMode = CLAY_TEXT_WRAP_NONE` was explicitly set. Default is `CLAY_TEXT_WRAP_WORDS`.

### Custom font loaded but not shown

- Did you call `CC_LoadFont()` **after** `CC_Init()`? Before `CC_Init()` raylib has no GL context and font loading fails silently with `-1`.
- Check the return value — `-1` means the load failed. Fall back to `0` to keep going:

  ```c
  int FONT_UI = CC_LoadFont("resources/Inter.ttf", 16);
  if (FONT_UI < 0) FONT_UI = 0;
  ```
- Are you passing the returned id into `.fontId`? The macro uses the global font when `.fontId` is `0`.

### Sidebar `Button`s visually overlap or don't stack

Make sure the parent `Column`'s `.layout.childGap` is set and that each `Button` has `.sizing = { Grow(), Fit() }` — `Grow()` on width so they fill the sidebar, `Fit()` on height so the button is only as tall as its padding + content.

## Build system quirks

### raylib fetched from source fails on Linux

You're missing X11/GL development headers. Install them (see [Getting Started → Build — Linux / macOS](Getting-Started#build--linux--macos)), or install a raylib package so CMake doesn't fall back to FetchContent.

### `find_package(raylib)` picks up the wrong version

Override explicitly:

```bash
cmake -S . -B build \
  -DCCOMPOSE_RAYLIB_VERSION=5.5 \
  -Draylib_ROOT=/path/to/raylib/install
```

Or delete `build/` and rebuild with `-DCCOMPOSE_BACKEND_RAYLIB=OFF -DCCOMPOSE_BACKEND_RAYLIB=ON` to force a clean FetchContent.

### CMake complains about `C_STANDARD`

You asked for a standard your compiler doesn't support:

```bash
cmake -S . -B build -DCCOMPOSE_C_STANDARD=11   # safest
cmake -S . -B build -DCCOMPOSE_C_STANDARD=17
cmake -S . -B build -DCCOMPOSE_C_STANDARD=23   # needs a modern compiler
```

MSVC and older GCC versions may not accept `23` even with a recent ccompose.

## Still stuck?

- Read `include/ccompose.h` — it's the authoritative reference and has the most detailed doc comments.
- Check the smoke test (`tests/smoke_test.c`) for a minimal working headless program.
- Check the demo (`examples/demo.c`) for a full raylib-backed example with interactive buttons.
- File an issue at the [ccompose repo](https://github.com/rizukirr/ccompose) with a minimal reproducer.
