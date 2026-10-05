# Interaction — `Button`, `CC_Hovered`, `CC_Clicked`

ccompose's interaction helpers sit on top of Clay's `Clay_PointerOver()`. Every frame, `CC_Begin()` forwards the raylib mouse state into Clay, and three small pieces build on that:

| Thing | What it is |
| --- | --- |
| `CC_Hovered("id")` | Macro — `true` while the mouse is over the element. |
| `CC_Clicked("id")` | Macro — `true` on the frame the left mouse button was **pressed** while hovering the element. |
| `Button("id", ...)` | Scoped-block macro, same shape as `Row`/`Column`/`Box`. Opens a `CLAY_LEFT_TO_RIGHT` element and lowers its background alpha while hovered or pressed. Pairs with `CC_Hovered` / `CC_Clicked`. |

ccompose follows the **immediate-mode query idiom** (like Dear ImGui): you declare the UI element and query its state by id. Clay tracks pointer state against the previous frame's layout, so the first frame a button becomes visible it will not register a hover until the next `CC_Begin` tick.

## Typical pattern

```c
if (CC_Clicked("Save")) save_file();

Button("Save",
       .layout = { .padding        = PadAll(12),
                   .childAlignment = { .x = AlignXCenter(),
                                       .y = AlignYCenter() } },
       .backgroundColor = Color( 40, 100, 200, 255),
       .cornerRadius = RadiusAll(8)) {
    Text("Save",
         .textColor = Color(255, 255, 255, 255),
         .fontSize  = 16);
}
```

The `CC_Clicked` query can appear **before or after** the `Button` block — placement doesn't matter within the same frame, because the hover/click check runs against the previous frame's layout. Putting the query above the button keeps the handler close to the element it targets.

## Why not a callback?

ccompose deliberately does **not** expose an `.onClick = fn` field, because:

1. `Clay_ElementDeclaration` is Clay's struct — we can't add fields to it without either wrapping (uglier ergonomics) or mirroring (fragile when Clay upgrades).
2. Immediate-mode UI libraries are built around queries, not callbacks. Queries compose trivially with your app's state (`if (CC_Clicked(...)) state.page = ...`) and don't require threading a `void *userData` through every handler.
3. The query pattern matches Dear ImGui, microui, and the other IMGUI-style libraries C developers are most likely coming from.

If you want callback-style handling, use `Clay_OnHover()` directly — it takes a function pointer and `void *userData` and is called with a `Clay_PointerData` struct that distinguishes hover from press:

```c
static void on_save(Clay_ElementId id, Clay_PointerData data, void *ud) {
    if (data.state == CLAY_POINTER_DATA_PRESSED_THIS_FRAME) save_file();
}

Button("Save", .backgroundColor = ...) {
    Clay_OnHover(on_save, NULL);
    Text("Save", ...);
}
```

## `CC_Hovered`

```c
#define CC_Hovered(id) CC_PointerOver(CC_SID(CC__Str(id)))
```

Thin wrapper around `Clay_PointerOver` with a runtime string-id constructor. The `id` argument is any `const char *` — string literal, stack buffer, or pointer into another string. `CC__Str` interns it via `CC_StrIntern` and `CC_SID` hashes the interned `CC_String` into a `Clay_ElementId`.

```c
Box("Ping",
    .layout          = { .sizing = { Fixed(40), Fixed(40) } },
    .backgroundColor = CC_Hovered("Ping")
                           ? Color(80, 200, 80, 255)
                           : Color(40, 120, 40, 255),
    .cornerRadius    = RadiusAll(6)) { }
```

The id passed to `CC_Hovered` / `CC_Clicked` must match the id used on the element you want to query — same `const char *` contents hash to the same `Clay_ElementId`. For per-iteration ids inside a loop, format them into a buffer with `snprintf` and pass that, or use `CC_IDI("row", i)` + raw `Clay_PointerOver` directly if you want the index-offset hash variant.

## `CC_Clicked`

```c
#define CC_Clicked(id_literal) \
    (CC__MousePressedThisFrame() && CC_Hovered(id_literal))
```

Returns `true` on the single frame the user clicks (left mouse button transitions from up → down) while hovering the element. Short-circuits on the mouse-state check first, so the Clay hash is only computed on frames where there was actually a press.

```c
if (CC_Clicked("Delete")) confirm_delete();
```

`CC__MousePressedThisFrame()` is backed by `IsMouseButtonPressed(MOUSE_BUTTON_LEFT)` in the raylib backend and is a hard `false` in [headless mode](Headless-Mode), so `CC_Clicked` is always false in tests — use `Clay_SetPointerState()` directly if you need to simulate clicks.

## `Button`

```c
#define Button(id_literal, ...) \
    CC_BUTTON_IMPL_(CC_SCOPE_NAME_(__COUNTER__), CC__Str(id_literal), __VA_ARGS__)
```

Button opens a `CLAY_LEFT_TO_RIGHT` element through `CC_OpenButton`. It has the same scoped-block shape as `Row` and the same full `Clay_ElementDeclaration` field access, plus one default behavior: pointer feedback on the background color.

| Pointer state | Background alpha |
| --- | --- |
| Not over the button | As declared |
| Over the button | Declared alpha x `CC_BUTTON_HOVER_ALPHA` (default `0.85f`) |
| Over the button, left button held | Declared alpha x `CC_BUTTON_PRESS_ALPHA` (default `0.70f`) |

Only the alpha channel changes, so the button blends toward whatever is drawn behind it. Text, border and layout are untouched.

**Tuning.** Both factors are `#ifndef`-guarded macros. Define them before including `ccompose.h`, or pass `-DCC_BUTTON_HOVER_ALPHA=0.9f` to the compiler. The values are compile-time and apply to every button.

**Opting out.** Use `Row("id", ...)` with the same arguments. `Row` injects nothing, and `CC_Hovered` / `CC_Clicked` work on any element id.

**Transparent buttons.** A background with alpha 0 has nothing to scale, so a ghost button needs its own swap: `.backgroundColor = CC_Hovered("Ghost") ? COLOR_HOVER : COLOR_TRANSPARENT`.

**Give it a non-empty id.** An empty-id Button (`Button("", ...)`) still shows the feedback, but `CC_Hovered("")` and `CC_Clicked("")` have nothing to target.

### Anatomy

```c
Button("SaveBtn",
       //            ─── Clay_ElementDeclaration fields ───
       .layout          = { .padding        = PadAll(12),
                            .childAlignment = { .x = AlignXCenter(),
                                                .y = AlignYCenter() } },
       .backgroundColor = Color( 40, 100, 200, 255),  // alpha drops on hover and press
       .cornerRadius    = RadiusAll(8),
       .border          = { .color = Color(20, 60, 140, 255),
                            .width = { .left = 1, .right = 1,
                                       .top  = 1, .bottom = 1 } }) {
    //  ─── children (just like a Row) ───
    Text("Save",
         .textColor = Color(255, 255, 255, 255),
         .fontSize  = 16);
}
```

## Recipes

### Sidebar navigation

Every entry is a `Button` whose idle background is fully transparent; on hover it fades in a darker surface, and a click rebinds the current page.

```c
static const char *current_page = "Home";

static const CC_Color COLOR_TEXT        = {236, 236, 236, 255};
static const CC_Color COLOR_HOVER       = { 48,  48,  58, 255};
static const CC_Color COLOR_TRANSPARENT = {  0,   0,   0,   0};

Column("Sidebar",
       .layout = { .sizing = { Fixed(220), Grow() },
                   .padding = PadAll(16),
                   .childGap = 8 }) {

    if (CC_Clicked("NavHome"))    current_page = "Home";
    Button("NavHome",
           .layout = { .sizing = { Grow(), Fit() },
                       .padding = PadSymmetric(12, 8),
                       .childAlignment = { .y = AlignYCenter() } },
           .backgroundColor = CC_Hovered("NavHome")
                                  ? COLOR_HOVER : COLOR_TRANSPARENT,
           .cornerRadius = RadiusAll(6)) {
        Text("Home", .textColor = COLOR_TEXT, .fontSize = 16);
    }

    if (CC_Clicked("NavSettings")) current_page = "Settings";
    Button("NavSettings",
           .layout = { .sizing = { Grow(), Fit() },
                       .padding = PadSymmetric(12, 8),
                       .childAlignment = { .y = AlignYCenter() } },
           .backgroundColor = CC_Hovered("NavSettings")
                                  ? COLOR_HOVER : COLOR_TRANSPARENT,
           .cornerRadius = RadiusAll(6)) {
        Text("Settings", .textColor = COLOR_TEXT, .fontSize = 16);
    }
}
```

### Custom hover and pressed colors

The default feedback covers the common case. For distinct colors per state, compute the color yourself. The default alpha change still applies on top, so use `Row` if you want only your own colors:

```c
bool held = CC_Hovered("Save") && IsMouseButtonDown(MOUSE_BUTTON_LEFT);

CC_Color bg;
if      (held)               bg = Color(20,  60, 140, 255);
else if (CC_Hovered("Save")) bg = Color(80, 140, 220, 255);
else                         bg = Color(40, 100, 200, 255);

Row("Save", .backgroundColor = bg, ...) { Text("Save", ...); }
```

`CC_Clicked` is true for a single frame (the press transition), so it suits actions and not a held-down look.

### Toggle / checkbox

```c
static bool enabled = false;

if (CC_Clicked("Toggle")) enabled = !enabled;

Button("Toggle",
       .layout = { .padding = PadAll(10), .childGap = 8,
                   .childAlignment = { .y = AlignYCenter() } },
       .backgroundColor = enabled
                              ? Color(40, 140, 80, 255)
                              : Color(60, 60, 70, 255),
       .cornerRadius = RadiusAll(6)) {
    Text(enabled ? "ON" : "OFF",
         .textColor = Color(255,255,255,255), .fontSize = 14);
}
```

## Gotchas

- **Pointer state lags by one frame.** The first frame a new element is visible, `CC_Hovered` / `CC_Clicked` will return `false` even if the mouse is over it — because Clay compares against the *previous* frame's layout. Usually invisible at 60+ FPS.
- **Ids hash by content, not pointer.** `Button("Save")` and `Button("Save")` in two different source locations refer to the same element. Passing a `char buf[]` that contains `"Save"` also matches. Make ids unique per element you want to address.
- **`CC_Clicked` is edge-triggered.** It only returns `true` for one frame per click. Store the result if you need to react in multiple places:

  ```c
  bool save_clicked = CC_Clicked("Save");
  if (save_clicked) save_file();
  if (save_clicked) show_toast();
  ```
- **A press that starts outside a button counts.** Holding the mouse down elsewhere and dragging onto a button shows the pressed alpha, because Clay does not record where a press started.
- **No double-click / right-click built in.** Use raylib's `IsMouseButtonPressed(MOUSE_BUTTON_RIGHT)` and the relevant Clay APIs directly.
