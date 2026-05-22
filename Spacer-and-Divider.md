# Spacer & Divider

Five leaf macros for inserting flexible gaps and visual separators. Unlike containers, these take no ID and no child block — they're single-statement calls and are **safe to use in loops**.

```c
HSpacer();                                    // grows horizontal
VSpacer();                                    // grows vertical
Spacer(.width = Grow(), .height = Fixed(12)); // explicit per-axis sizing
HDivider();                                   // 1px horizontal line, default grey
HDivider(.thickness = 2, .color = Color(...)); // styled horizontal line
VDivider();                                   // 1px vertical line
VDivider(.thickness = 2, .color = Color(...)); // styled vertical line
```

## Why leaves, not containers

ccompose's `Column` / `Row` / `Box` macros take a string ID that has to be unique per frame if you want to target it from hover, click, scroll persistence, or floating anchoring (see [Containers → ID guidance](Containers#id-guidance)). A spacer or divider never needs any of that — it's pure layout filler.

If you reused the id `"Spacer"` across multiple components in the same frame, Clay would emit:

```
ccompose/clay error: An element with this ID was already previously declared during this layout.
```

The leaf macros open an **anonymous** Clay element (`Clay__OpenElement()` without a hashed ID), so Clay synthesises a unique internal ID for every call. Loops just work:

```c
for (int i = 0; i < rows; i++) {
    Text(rows[i].label, ...);
    HDivider();
}
```

## HSpacer / VSpacer

`HSpacer()` has `.sizing = { Grow(), Fit() }`; `VSpacer()` has `.sizing = { Fit(), Grow() }`. Use `HSpacer` inside a `Row` and `VSpacer` inside a `Column` — the spacer eats the remaining main-axis space on the side you place it on.

```c
Row("Toolbar",
    .layout = { .sizing = { Grow(), Fixed(40) },
                .childAlignment = { .y = AlignYCenter() } }) {
    Text("File", ...);
    Text("Edit", ...);
    HSpacer();                // pushes the next child to the far right
    Text("Settings", ...);
}

Column("Card",
       .layout = { .sizing = { Grow(), Fixed(400) },
                   .padding = PadAll(16) }) {
    Text("Title", ...);
    Text("Subtitle", ...);
    VSpacer();                // pushes Actions to the bottom
    Row("Actions") { Button(...) { ... } }
}
```

Using `HSpacer` inside a `Column` (or `VSpacer` inside a `Row`) has no visible effect — growth only applies on the parent's main axis.

## Spacer (per-axis sizing)

`HSpacer` / `VSpacer` hard-code their sizing. When you want a different shape — a fixed-height gap, a percentage spacer, or grow on both axes — use `Spacer(.width, .height)` and pass any sugar helper (`Fit()`, `Grow()`, `Fixed(n)`, `Percent(p)`):

```c
Spacer();                                       // fit / fit — zero-sized stub
Spacer(.width  = Grow());                       // like HSpacer
Spacer(.height = Grow());                       // like VSpacer
Spacer(.width  = Grow(), .height = Grow());     // grow on both axes (fills parent)
Spacer(.height = Fixed(12));                    // 12px vertical gap in a Column
Spacer(.width  = Percent(0.25f));               // 25% of parent's width
```

Both fields default to `Fit()` — `Clay_SizingAxis` zero-initialises to `CLAY__SIZING_TYPE_FIT == 0`, so any axis you omit shrink-wraps. The opts struct:

```c
typedef struct {
    Clay_SizingAxis width;   // default Fit()
    Clay_SizingAxis height;  // default Fit()
} CC_SpacerOpts;
```

`Spacer` is the same anonymous leaf as `HSpacer` / `VSpacer`, so it's loop-safe and has no ID, hover, or click hook.

## HDivider / VDivider

Both take an optional designated-initializer `CC_DividerOpts` struct:

```c
typedef struct {
    float    length;      // size along the divider's flow axis in px; <= 0 => grow
    float    thickness;   // size across the divider's flow axis; 0 => 1.0
    CC_Color color;       // alpha == 0 => built-in mid-grey default
} CC_DividerOpts;
```

- `HDivider` runs along the X axis: `.length` controls width (defaults to `Grow()`), `.thickness` is the height.
- `VDivider` runs along the Y axis: `.length` controls height (defaults to `Grow()`), `.thickness` is the width.

```c
Column("Menu", .layout = { .childGap = 8 }) {
    Text("Item A", ...);
    HDivider();                                            // 1px, default grey
    Text("Item B", ...);
    HDivider(.thickness = 2,
             .color = Color(0x38, 0x3C, 0x44, 0xFF));      // thicker, custom
    Text("Item C", ...);
}

Row("Inline", .layout = { .childGap = 12 }) {
    Text("Home", ...);
    VDivider();
    Text("Docs", ...);
    VDivider();
    Text("Blog", ...);
}
```

### Defaults

- `length`: `<= 0` falls back to `Grow()` on the divider's flow axis.
- `thickness`: `0` falls back to `1.0` pixel.
- `color`: `{0}` (alpha zero) falls back to the built-in mid-grey (`#50545C`). Works regardless of whether `CC_Color` is byte or float.

### Fixed-length dividers

Pass `.length` to draw a divider that doesn't span the full parent — useful for short separators between siblings:

```c
Row("ButtonRow", .layout = { .childAlignment = { .y = AlignYCenter() } }) {
    Button("Save", ...)   { Text("Save",   ...); }
    VDivider(.length = 48, .color = Color(0x38,0x3C,0x44,0xFF));
    Button("Cancel", ...) { Text("Cancel", ...); }
}
```

## Limitations

- **No theme hook.** `CC_DividerDefaultColor` is hard-coded. Callers that want a theme-aware default should pass `.color` explicitly.

- **No hover / click.** Because the element is anonymous, `CC_Hovered` / `CC_Clicked` can't target it. If you need an interactive separator, promote it back to a named `Box` or `Button`.

## See also

- [Containers](Containers) — named, child-bearing elements.
- [Layout](Layout) — `.childGap`, `.childAlignment`, and the full sizing model.
- [Styling → Borders](Styling#borders) — `.border.width.betweenChildren` for Clay-native dividers drawn as part of the container, instead of as separate elements.
- [Troubleshooting](Troubleshooting) — duplicate-ID errors and how leaf macros avoid them.
