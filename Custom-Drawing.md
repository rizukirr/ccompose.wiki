# Custom Drawing

Clay lays out rectangles; it never paints anything. For the common cases (filled rect, text, image) the raylib backend emits standard render commands automatically. When you need **anything else** — a gradient, a chart, a vector path, a 3D viewport, a particle system — you hook in a callback via `Draw` / `DrawRow` / `DrawColumn`.

## The shape

```c
void paint(CC_BoundingBox bb, void *user);

Draw("canvas", paint, &state,
     .layout = { .sizing = { Grow(), Fixed(200) } },
     .cornerRadius = RadiusAll(8));
```

- `"canvas"` — the usual string-literal id (for hover / click / scroll identity).
- `paint` — your callback. Fires once per frame, inline at this element's position in the render command stream.
- `&state` — an opaque `void *` handed back to `paint`. May be `NULL`.
- `.layout / .cornerRadius / ...` — the normal `Clay_ElementDeclaration` fields. `.custom` is **reserved** — see gotchas below.

Three flavours differ only in child layout direction:

| Macro | Direction | Same as |
| --- | --- | --- |
| `Draw` | top-to-bottom | `Column` |
| `DrawRow` | left-to-right | `Row` |
| `DrawColumn` | top-to-bottom | `Column` |

## Callback signature

```c
typedef void (*CC_DrawFn)(CC_BoundingBox bb, void *user);
```

`bb` is the element's absolute-pixel rectangle (top-left origin, y grows down). Use `bb.x` / `bb.y` / `bb.width` / `bb.height` to position your primitives.

```c
static void paint_progress(CC_BoundingBox bb, void *user) {
    float *pct = (float *)user;         // 0.0 .. 1.0
    DrawRectangle((int)bb.x, (int)bb.y,
                  (int)(bb.width * (*pct)),
                  (int)bb.height,
                  (Color){ 80, 180, 255, 255 });
}

static float progress = 0.42f;
Draw("progress", paint_progress, &progress,
     .layout = { .sizing = { Grow(), Fixed(6) } },
     .backgroundColor = Color(40, 40, 50, 255),
     .cornerRadius = RadiusAll(3));
```

The callback fires **in-line with Clay's render command stream**, so:

- Children declared inside the `Draw` block stack on top of what you painted.
- Siblings rendered after still paint on top of both.
- The `.backgroundColor` you set on the Draw element is drawn **before** your callback runs.

## Leaf vs block form

```c
// Leaf — no children, callback draws everything:
Draw("canvas", paint_fn, &state,
     .layout = {.sizing = {Grow(), Fixed(200)}},
     .cornerRadius = RadiusAll(8));

// Block — callback draws first, children layered on top:
Draw("canvas", paint_fn, &state, .layout = {...}) {
    Text("Overlay", .fontSize = 20, ...);
}
```

Both compile to the same scoped-block `for` loop that the other container macros use — so everything in [Containers → Control-flow caveats](Containers#control-flow-caveats) applies (`break` is unsafe, wrap in braces inside `if` / `while`).

## Passing state

`user` is typically a struct of per-draw state (colors, counters, animation phase, pointers to textures you don't want to hardcode). It must stay valid until **the end of** `CC_End()` — the callback runs during `Clay_EndLayout`, long after the macro itself returned.

```c
typedef struct Chart {
    const float *samples;
    int count;
    Color stroke;
} Chart;

static void paint_chart(CC_BoundingBox bb, void *user) {
    Chart *c = (Chart *)user;
    // ... draw c->samples across [bb.x, bb.x+bb.width] ...
}

Chart c = { my_series, 128, (Color){ 200, 220, 255, 255 } };
Draw("chart", paint_chart, &c,
     .layout = { .sizing = { Grow(), Fixed(120) } });
```

Stack-allocating on the caller's frame is fine — `CC_End()` runs before that frame unwinds.

## `.custom` is reserved

`.custom` is assigned **last** inside the `Draw` macro, so a user-supplied `.custom = {...}` field is silently overwritten. That slot is owned by ccompose to carry the draw callback to the renderer.

```c
// ❌ will not reach your callback, because the macro stomps .custom afterwards
Draw("canvas", paint, NULL,
     .custom = { .customData = my_thing },
     .layout = { ... });
```

The same goes for `.custom = Shadow(...)`: on a `Draw` element it is dropped. Put the shadow on a parent element that wraps the drawn one. See [Styling](Styling#shadow).

If you really need your own `.custom` payload for something unrelated, use `Element` / `Column` / `Row` / `Box` directly and call `CC_AcquireDrawSlot` yourself — see the escape hatch below.

## Slot pool

The draw-slot storage is a fixed-size per-frame pool (default `CC_DRAW_POOL_SIZE = 128` entries) that resets at every `CC_Begin()`. No heap allocation. If the pool is exhausted:

- `CC_AcquireDrawSlot` returns `NULL`.
- `Draw` / `DrawRow` / `DrawColumn` still open a layout element, but `.custom.customData` ends up `NULL`, which the renderer treats as "no callback" — your element renders its normal decoration (background, border, corners) but the callback never fires.
- No error is reported — check return values yourself if you're approaching the cap.

Every [`CircularProgress`](Progress) ring takes one slot from this pool too, so rings and `Draw` elements count toward the same cap.

128 callbacks per frame is enough for almost any UI. If you're hitting it you probably want to batch inside a single callback that iterates, or re-architect.

## Escape hatch: attaching a callback to a non-Draw element

The macros cover most cases. For runtime-direction elements or when you want `.custom` yourself, call `CC_AcquireDrawSlot` directly:

```c
Element(direction, "canvas",
        .layout = { .sizing = { Grow(), Fixed(200) } },
        .custom = { .customData = CC_AcquireDrawSlot(paint_fn, &state) }) {
    /* optional children */
}
```

The returned pointer is valid until the next `CC_Begin()`. Don't hold onto it across frames.

## Gotchas

- **Headless mode**: `Draw` / `DrawRow` / `DrawColumn` compile under `-DCCOMPOSE_BACKEND_RAYLIB=OFF`, but the callback never fires (no renderer consumes the `.custom` slot). Acquiring a slot returns `NULL` in the headless build. Useful for exercising layout without dragging in raylib.
- **Callback order**: within a frame, callbacks fire in the order Clay emits render commands — which is the order you declared the elements in your layout. Don't depend on a specific draw order across unrelated branches.
- **No clipping**: your callback is free to draw outside `bb` — nothing enforces staying inside the element's rectangle. If you need overflow hidden, set `.clip` on the Draw element or on one of its ancestors. See [Scroll & Clip](Scroll).
- **Vendored 3D demo**: the raylib renderer also handles Clay's CUSTOM channel for the vendored 3D-model demo. ccompose tags its slots with `_tag = -1` so the renderer can distinguish them; don't set `_tag` yourself.

## See also

- [Containers](Containers) — `Column` / `Row` / `Box` / `Element` for normal flow.
- [Lifecycle](Lifecycle) — when `CC_Begin` / `CC_End` run and when the pool resets.
- [Headless Mode](Headless-Mode) — compile-time backend switch.
