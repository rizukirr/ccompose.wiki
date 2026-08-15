# Architecture

This page explains how ccompose fits together internally — what's doing what, where allocations happen, and how the macro expansion works. You don't need any of this to *use* ccompose; it's here for debugging and contributors.

## Layers

Three layers, all statically linked into a single `ccompose` library target:

```
┌──────────────────────────────────────────┐
│ your app                                  │
├──────────────────────────────────────────┤
│ ccompose macros & lifecycle               │
│  (Column, Row, Box, Button, Text, CC_*)   │
│   include/ccompose.h + src/ccompose.c     │
├──────────────────────────────────────────┤
│ Clay (layout engine, vendored)            │
│   include/clay.h, external/clay/          │
├──────────────────────────────────────────┤
│ raylib backend (optional, bundled)        │
│   renderer/raylib/clay_renderer_raylib.c  │
└──────────────────────────────────────────┘
```

### Clay

The actual layout engine. Vendored at `include/clay.h` (with a mirror at `external/clay/` used for the FetchContent-shaped vendor drop). Clay owns all per-frame layout state in its own arena — ccompose adds **no additional allocation** after `CC_Init()`.

Treat `include/clay.h` and `external/clay/` as read-only vendor code. Upgrades should be atomic and documented.

### ccompose core

A thin macro + function layer that wraps Clay's element-open/configure/close API in a scoped-block DSL. The entire public surface lives in one header (`include/ccompose.h`) and one implementation file (`src/ccompose.c`).

### raylib backend

Window, input, and rendering glue. Lives at `renderer/raylib/` and includes the upstream raylib renderer from Clay's source tree. The header `renderer/raylib/raylib.h` is exposed **publicly** through the `ccompose` CMake target, so any app that `#include "ccompose.h"` also pulls in raylib's full API — you can mix raylib types (`Vector2`, `Font`, `FLAG_*`) with ccompose macros in the same file.

When you build with `-DCCOMPOSE_BACKEND_RAYLIB=OFF`:
- The raylib headers are **not** added to the public include path.
- `CCOMPOSE_NO_BACKEND` is defined on the library target (propagates to consumers).
- The whole raylib block in `src/ccompose.c` is `#ifdef`'d out.
- raylib is not linked.

See [Headless Mode](Headless-Mode) for the runtime implications.

## How the container macros expand

A call like:

```c
Column("Root", .backgroundColor = Color(18,18,20,255)) {
    Text("hi", .fontSize = 14, .textColor = Color(255,255,255,255));
}
```

expands (roughly) to:

```c
for (CC_Scope cc_scope_42_ = CC_OpenElement(
         CC_StrIntern("Root"),                           // interned CC_String
         CLAY_TOP_TO_BOTTOM,
         (Clay_ElementDeclaration){
             .backgroundColor = (Clay_Color){18,18,20,255},
         });
     cc_scope_42_.active;
     CC_CloseScope(&cc_scope_42_)) {
    Clay__OpenTextElement(
        CC_StrIntern("hi"),
        (Clay_TextElementConfig){
            .fontSize = 14,
            .textColor = (Clay_Color){255,255,255,255},
        });
}
```

Three things to notice:

1. **Single-iteration `for` loop.** This is the scoped-block trick. The init clause runs `CC_OpenElement` (which calls `Clay__OpenElement` + `Clay__ConfigureOpenElement` internally), `.active` keeps the loop body executing exactly once, and the step clause runs `CC_CloseScope` (which calls `Clay__CloseElement`) before the loop exits. This is why `break` inside the body is dangerous — it skips the step clause. See [Containers → Control-flow caveats](Containers#control-flow-caveats).

2. **Runtime id interning.** The id passes through `CC__Str` → `CC_StrIntern`, which copies the bytes into a process-lifetime pool and returns a `CC_String` with a stable pointer. Ids therefore hash by *content*, not by source-pointer identity — any `const char *` works (literal, stack buffer, `snprintf`'d string). There is no compile-time string-literal enforcement.

3. **`__COUNTER__` scope names.** The scope variable is named with `__COUNTER__` (here `cc_scope_42_`), so nested blocks each get a unique name and don't trigger `-Wshadow` at arbitrary depth.

## Frame loop

```
CC_Begin()
  ├─ (raylib) read window size, mouse, wheel, frame time
  ├─ Clay_SetLayoutDimensions
  ├─ Clay_SetPointerState
  ├─ Clay_UpdateScrollContainers
  └─ Clay_BeginLayout

your UI code
  └─ Column/Row/Box/Button/Text macros → Clay__OpenElement/Configure/Close

CC_End()
  ├─ Clay_EndLayout(GetFrameTime())      → Clay_RenderCommandArray
  └─ (raylib)
       ├─ BeginDrawing
       ├─ ClearBackground
       ├─ Clay_Raylib_Render(commands, fonts)
       └─ EndDrawing
```

No state survives between `CC_Begin` and `CC_End` other than what Clay itself stores in its arena. Your UI-building code is pure with respect to Clay — it describes the layout fresh every frame.

## Memory model

Exactly one heap allocation happens inside ccompose, in `CC_Init`:

```c
uint32_t memory_size = Clay_MinMemorySize();
cc__arena_memory = malloc(memory_size);
Clay_Arena arena = Clay_CreateArenaWithCapacityAndMemory(memory_size, cc__arena_memory);
Clay_Initialize(arena, cc__viewport, /* error handler */);
```

This arena holds Clay's per-frame element pool, text measurement cache, and internal bookkeeping. It's freed in `CC_Shutdown` (also via `atexit`).

If you blow out Clay's capacity — too many elements, too much text — you'll see one of:

- `CLAY_ERROR_TYPE_ELEMENTS_CAPACITY_EXCEEDED`
- `CLAY_ERROR_TYPE_TEXT_MEASUREMENT_CAPACITY_EXCEEDED`

Increase the relevant limit by calling Clay's own setters after `CC_Init`:

```c
CC_Init();
Clay_SetMaxElementCount(16384);
Clay_SetMaxMeasureTextCacheWordCount(32768);
```

These take effect on the **next** arena reset — i.e. the next `CC_Begin` — not the current frame.

## Font management

Up to `CC_MAX_FONTS` (16) custom slots plus slot 0 (the raylib default font). Fonts are loaded with `CC_LoadFont` **after** `CC_Init` so raylib has an active GL context. The font array is walked by `Clay_Raylib_Render` to resolve `fontId` → `Font`.

Loading and global selection are separate. `CC_InitFont(fontId, base_size)` takes an id `CC_LoadFont` already handed out and stores it as the "global" slot id that `Text` uses when `.fontId` is zero, plus a global default text size that `Text` uses when `.fontSize` is zero. One `CC_InitFont` call at startup lets the rest of your code omit both fields entirely. Because it touches no GPU state, it is one shared implementation across both backends — only the `fontId` bounds check is backend-specific.

A parallel `CC_SetGlobalFontColor` / `CC_GetGlobalFontColor` pair stores a default text color (initialized to `ColorHex(0xFFFFFF)`) that `Text` falls back to when `.textColor` is omitted. All three globals (font id, text size, text color) are plain file-scope statics in `src/ccompose.c` — no Clay state, no per-frame cost.

## Build targets

From `CMakeLists.txt`:

| Target | What it is |
| --- | --- |
| `ccompose` | Main static library (with or without raylib backend depending on `CCOMPOSE_BACKEND_RAYLIB`). |
| `ccompose::ccompose` | Alias of `ccompose` for subdirectory consumers. |
| `ccompose_demo` | Example binary, only built when `CCOMPOSE_BUILD_EXAMPLES` and the raylib backend are both on. |
| `ccompose_headless` | **Separate** static library that always builds `src/ccompose.c` with `-DCCOMPOSE_NO_BACKEND`. Only used by the smoke test, so headless tests run regardless of the main target's backend config. |
| `ccompose_smoke_test` | Registered with CTest, links against `ccompose_headless`. |

The split between `ccompose` and `ccompose_headless` means:

- Top-level builds can have the raylib backend on **and** still run headless tests.
- Tests never accidentally link against raylib.
- Adding new tests requires linking them to `ccompose_headless`, not `ccompose`.

## Warning discipline

Clay and the raylib renderer each emit their own warnings. Both TUs are built with `-w` to keep third-party noise out of ccompose's output — downstream targets can enable their own warning flags without being flooded. This is why you won't see any pedantic warnings from `src/ccompose.c` in normal builds.

## Low-level escape hatches

The wrapper macros (`Column`, `Row`, `Box`, `Element`, `Button`, `Text`, `CC_Hovered`, `CC_Clicked`) are the recommended API. The pieces they're built on are also public, in case you need them — for example, when writing your own scoped-block macro, integrating with raw Clay calls, or building elements with runtime ids that don't go through the macro layer.

| Symbol | Role |
| --- | --- |
| `CC_String CC_StrIntern(const char *s)` | Intern a NUL-terminated C string into a process-lifetime pool and return a `CC_String` (alias for `Clay_String`) with a stable pointer + length. Used internally by every `Column`/`Row`/`Text`/`Image`/`CC_Hovered` id argument. Empty / `NULL` input returns a zero-length string. |
| `CC__Str(s)` macro | One-character alias for `CC_StrIntern(s)`. Used by the public macros so they read uniformly. |
| `CC_SID` macro | Build a `Clay_ElementId` from a `CC_String` at runtime (`#define CC_SID CLAY_SID`). |
| `CC_PointerOver` | Alias for `Clay_PointerOver`. `CC_Hovered("id")` expands to `CC_PointerOver(CC_SID(CC__Str("id")))`. |
| `CC_OpenElement(CC_String id, CC_LayoutDirection direction, CC_ElementDeclaration decl)` | Open a Clay element and push it onto the stack. Returns a `CC_Scope` whose `.active` field is `1` for the body iteration. |
| `CC_CloseScope(CC_Scope *)` | Closes the open element via `Clay__CloseElement` and flips `.active` to `0` so the for-loop terminates. |
| `CC_IDI(label, index)` macro | Index-offset element id — hash a `(label, index)` pair into a `CC_ElementId`. Useful for list rows / grid cells. Alias for `CLAY_IDI`. |

Most app code never touches these directly. They're documented so contributors and adventurous users can build on top of the same primitives the macros use.

## Why the `CC_*` / `cc__*` split

- **`CC_*`** — public API. Functions, types, and macros intended for app code.
- **`cc__*`** — internal statics and file-local state. `cc__arena_memory`, `cc__backend_init`, `cc__fonts`, etc.
- **`CC__*`** (double underscore) — "internal but header-visible". Used for hooks that must be reachable from macros in the header but shouldn't be called directly. `CC__MousePressedThisFrame`, `CC__TextStyleWithGlobalFont`.

If you're writing app code, stick to `CC_*`. If you see `CC__` or `cc__`, that's ccompose-internal plumbing.
