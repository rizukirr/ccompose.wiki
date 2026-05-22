# Scroll & Clip

Clipping and scrolling share one configuration block — `.clip = { ... }` — which is a `Clay_ClipElementConfig`. The same field both clips overflow and, via `.childOffset`, lets you scroll the clipped contents.

ccompose layers a small `CC_Scroll` helper on top of `.clip` to drive the offset from raylib's wheel and click-drag input, with auto-clamping against measured content bounds. You can also drive `.childOffset` by hand for full control.

## Basic clip (overflow hidden)

Set `.horizontal` / `.vertical` to clip children that overflow the bounding box:

```c
Column("Card",
       .layout = { .sizing = { Fixed(240), Fixed(120) } },
       .clip   = { .vertical = true }) {
    // children taller than 120px get clipped
}
```

This is the "CSS `overflow: hidden`" equivalent. Without `.clip`, Clay lets children paint outside the parent's bounds.

## Clip shorthands

For the three common shapes there are macros that build the `.clip` struct for you:

| Helper | Returns | Equivalent |
| --- | --- | --- |
| `ClipX(offset)` | `CC_ClipElementConfig` | `{ .horizontal = true, .childOffset = offset }` |
| `ClipY(offset)` | `CC_ClipElementConfig` | `{ .vertical = true, .childOffset = offset }` |
| `ClipXY(offset)` | `CC_ClipElementConfig` | `{ .horizontal = true, .vertical = true, .childOffset = offset }` |

`offset` is a `CC_Vector2` — typically `s.offset` from a [`CC_Scroll`](#scrollable-list--cc_scroll-recommended) state.

```c
Column("List", .clip = ClipY(s_list.offset), ...) { ... }
Row("Strip",   .clip = ClipX(s_strip.offset), ...) { ... }
Box("Canvas",  .clip = ClipXY(s_canvas.offset), ...) { ... }
```

For overflow-hidden with no scrolling, pass a zero offset or use the literal form: `.clip = { .vertical = true }`.

## Scrollable list — `CC_Scroll` (recommended)

> *Added in v0.0.1-alpha01*

Hold scroll state in a caller-owned `CC_Scroll` and call `CC_ScrollUpdate` once per frame *before* the layout block. ccompose handles wheel + click-drag input and clamps the offset against Clay's measured content size from the previous frame.

```c
static CC_Scroll s_list;   // persists across frames

void DrawList(void) {
    CC_ScrollUpdate(&s_list, "List",
                    .vertical = true, .wheel = true, .drag = true);

    Column("List",
           .layout = { .sizing = { Grow(), Fixed(300) }, .childGap = 4 },
           .clip   = ClipY(s_list.offset)) {
        for (int i = 0; i < 500; ++i) {
            char buf[32];
            snprintf(buf, sizeof buf, "Item %d", i);
            Text(buf, .textColor = Color(230,230,230,255), .fontSize = 14);
        }
    }
}
```

The id passed to `CC_ScrollUpdate` must match the id on the scroll container — that's how ccompose finds the layout dimensions for hover detection and clamping.

### `CC_Scroll`

| Field | Type | Meaning |
| --- | --- | --- |
| `.offset` | `CC_Vector2` | Pass this into `.clip.childOffset`. Negative values scroll toward the end (Clay subtracts the offset from each child's position). |
| `.dragging` | `bool` | Internal — tracks an active press-drag. Don't touch. |

### `CC_ScrollConfig` (designated-init into `CC_ScrollUpdate`)

| Field | Default | Meaning |
| --- | --- | --- |
| `.horizontal` | `false` | Enable horizontal axis. |
| `.vertical`   | `false` | Enable vertical axis. |
| `.drag`       | `false` | Enable click-and-drag scrolling (left mouse button). |
| `.wheel`      | `false` | Enable mouse-wheel scrolling. When only horizontal is enabled, the vertical wheel also scrolls X. |
| `.wheelSpeed` | `40.0f` (when `0`) | Pixels per wheel unit. |
| `.noClamp`    | `false` | Skip the auto-clamp. Useful for overscroll bounce, animated content where the previous-frame bounds are wrong, or when you want to clamp yourself. |

Auto-clamp uses `Clay_GetScrollContainerData`, which returns *previous-frame* dimensions — fine for stable content, off by one frame for content that resized this tick.

## Horizontal carousel

A horizontal scroll strip works the same way — flip the axis flag in both `CC_ScrollUpdate` and `.clip`. Children must have an **intrinsic width** (`Fixed` or `Fit`); a `Grow()` child compresses to the viewport and there's nothing to scroll.

```c
static CC_Scroll s_strip;

CC_ScrollUpdate(&s_strip, "Carousel",
                .horizontal = true, .wheel = true, .drag = true);

Row("Carousel",
    .layout = { .sizing = { Grow(), Fit() }, .childGap = 16 },
    .clip   = { .horizontal  = true,
                .childOffset = s_strip.offset }) {
    for (int i = 0; i < count; ++i) {
        Column("Card",
               .layout = { .sizing = { Fixed(180), Fit() },   // NOT Grow()
                           .padding = PadAll(16) },
               .backgroundColor = COLOR_SURFACE_ALT,
               .cornerRadius = RadiusAll(12)) {
            // card contents
        }
    }
}
```

When only the horizontal axis is enabled, the regular vertical scroll wheel also drives `offset.x` — so users can scroll the strip without holding Shift.

## Two-axis scroll

Enable both axes to get a 2D scroll region (think map, image canvas, code editor):

```c
static CC_Scroll s_canvas;

CC_ScrollUpdate(&s_canvas, "Canvas",
                .horizontal = true, .vertical = true,
                .wheel = true, .drag = true);

Box("Canvas",
    .layout = { .sizing = { Grow(), Grow() } },
    .clip   = { .horizontal  = true,
                .vertical    = true,
                .childOffset = s_canvas.offset }) {
    // huge content
}
```

## Manual offset (advanced)

For full control — custom input sources (keyboard, touch, gamepad), inertia, snap-to-item, animated programmatic scroll — skip `CC_ScrollUpdate` and drive `.childOffset` yourself:

```c
typedef struct { float scroll_y; } AppState;
static AppState state = {0};

static void update_scroll(AppState *s, float content_h, float view_h) {
    float wheel = GetMouseWheelMove() * 30.0f;
    s->scroll_y -= wheel;
    float max = content_h - view_h;
    if (max < 0)            max = 0;
    if (s->scroll_y < 0)    s->scroll_y = 0;
    if (s->scroll_y > max)  s->scroll_y = max;
}

Column("List",
       .layout = { .sizing = { Grow(), Fixed(300) } },
       .clip   = { .vertical    = true,
                   .childOffset = { 0, -state.scroll_y } }) {
    // children...
}
```

You can also read `Clay_GetScrollContainerData(CLAY_ID("List"))` for measured content/viewport dimensions and clamp against those — that's exactly what `CC_ScrollUpdate` does internally.

## Interaction with `Clay_PointerOver`

Clay knows about clip regions — `Clay_PointerOver` (and therefore [`CC_Hovered` / `CC_Clicked`](Interaction)) return `false` for elements that are clipped *out of view* by a parent's `.clip`. A scrolled-away button stops responding to hover automatically; no manual visibility check needed.

`CC_ScrollUpdate` uses the same hit-test internally, so drag only starts when the press lands on the visible scroll viewport.

## Headless mode

In [headless builds](Headless-Mode) (`CCOMPOSE_NO_BACKEND`) there is no raylib input source — `CC_ScrollUpdate` is a no-op stub. Set `CC_Scroll.offset` directly in tests, or feed input through `Clay_SetPointerState` and skip the helper.

## Gotchas

- **Children must have intrinsic size on the scroll axis.** A `Grow()` child along the scroll axis compresses to the viewport and nothing ever overflows. Use `Fixed` or `Fit`.
- **`.childOffset` is `Clay_Vector2`, not raylib `Vector2`.** They have the same layout but C treats them as distinct types — declare your own offsets as `CC_Vector2` (aliased to `Clay_Vector2`) to avoid `incompatible type` errors with designated init.
- **Clamp is one frame behind.** `CC_ScrollUpdate` clamps against the *previous* frame's content size. For content that grows or shrinks dynamically, the first frame after a size change can briefly allow overscroll; set `.noClamp` and clamp yourself if that matters.
- **Scrollbar rendering is not built in.** ccompose emits no scrollbar. Compose one yourself with a `Floating` box and a `Fit()` thumb sized from `view_size / content_size`.
- **Smooth scrolling / momentum is your job.** Both `CC_ScrollUpdate` and raw `.childOffset` apply input raw. For inertia, store a velocity and decay it after release; for snap-to-item, animate `s_list.offset.x` toward the target each frame.
