# Scroll & Clip

Clipping and scrolling share one configuration block — `.clip = { ... }` — which is a `Clay_ClipElementConfig`. The same field both clips overflow and, via `.childOffset`, lets you scroll the clipped contents.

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

## Scrollable list

Clay doesn't own scroll state — you do. Store a per-list offset in app state and feed it back via `.childOffset`:

```c
typedef struct { float scroll_y; } AppState;
static AppState state = {0};

Column("List",
       .layout = { .sizing = { Grow(), Fixed(300) }, .childGap = 4 },
       .clip   = { .vertical    = true,
                   .childOffset = { 0, state.scroll_y } }) {
    for (int i = 0; i < 500; ++i) {
        char buf[32];
        int  len = snprintf(buf, sizeof buf, "Item %d", i);
        TextN(buf, len, .textColor = Color(230,230,230,255), .fontSize = 14);
    }
}
```

`CC_Begin()` calls `Clay_UpdateScrollContainers(true, wheel, dt)` every frame using raylib's scroll wheel — so Clay is ingesting scroll input into its own scroll containers. To drive `.childOffset` from that you have two options:

**Option 1 — let Clay own the offset.** Use Clay's `Clay_GetScrollContainerData(CLAY_ID("List"))` to read Clay's internal scroll position for that element and feed it back into `.childOffset`.

**Option 2 — drive it yourself.** Read `GetMouseWheelMoveV()` in your frame loop, clamp, and store into your own `state.scroll_y`. This is the lowest-friction path and gives you full control over clamping, inertia, and keyboard/touch input:

```c
static void update_scroll(AppState *s, float content_height, float view_height) {
    float wheel = GetMouseWheelMove() * 30.0f;       // 30 px per tick
    s->scroll_y -= wheel;
    float max   = content_height - view_height;
    if (max < 0) max = 0;
    if (s->scroll_y < 0)   s->scroll_y = 0;
    if (s->scroll_y > max) s->scroll_y = max;
}
```

## Fields

| Field | Meaning |
| --- | --- |
| `.horizontal` | `true` → clip and allow horizontal scroll via `.childOffset.x` |
| `.vertical`   | `true` → clip and allow vertical scroll via `.childOffset.y` |
| `.childOffset` | `Clay_Vector2` of pixels to subtract from every child's position. Positive `y` scrolls down the list. |

Clay's scroll container also tracks pointer interaction — hovering a scrollable element routes wheel input to that element's offset automatically when you use Clay's own scroll-data API.

## Two-axis scroll

Enable both axes to get a 2D scroll region (think map, image canvas, code editor):

```c
Box("Canvas",
    .layout = { .sizing = { Grow(), Grow() } },
    .clip   = { .horizontal = true,
                .vertical   = true,
                .childOffset = { state.cam_x, state.cam_y } }) {
    // huge content
}
```

## Interaction with `Clay_PointerOver`

Clay knows about clip regions — `Clay_PointerOver` (and therefore [`CC_Hovered` / `CC_Clicked`](Interaction)) return `false` for elements that are clipped *out of view* by a parent's `.clip`. That means a scrolled-away button stops responding to hover automatically; you don't need a manual visibility check.

## Gotchas

- **Clay does not auto-clamp `.childOffset`.** Feed it values that make sense for your content length — or read Clay's measured layout size via `Clay_GetElementData()`.
- **Scrollbar rendering is not built in.** ccompose emits no scrollbar by default. Compose one yourself with a `Floating` box and a `Fit()` thumb sized from `view_height / content_height`.
- **Smooth scrolling is your job.** `.childOffset` is applied raw. For momentum / easing, lerp your stored offset toward a target each frame.
