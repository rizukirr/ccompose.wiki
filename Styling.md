# Styling

Visual surface fields are set as top-level members of the element declaration — they live alongside `.layout`, not nested inside it. This page covers backgrounds, corner radius, borders, and aspect ratio. For images, see the dedicated [Images](Images) page.

## Colors

`Color(r, g, b, a)` constructs a `CC_Color` with 0–255 channels, alpha included:

```c
Color(18, 18, 20, 255)    // opaque near-black
Color(255, 0, 0, 128)     // translucent red
```

It's a compound-literal macro, so it's usable anywhere a `CC_Color` is expected — element declarations, text styles, borders, overlays. `CC_Color` is a typedef of `Clay_Color`; both spellings are interchangeable.

### Hex form

`ColorHex(rgb)` and `ColorHexA(rgba)` take CSS-style hex literals and unpack them into a `CC_Color` at compile time. Use them when you want to paste palette values straight out of a design tool.

```c
.backgroundColor = ColorHex(0x1E1E22),           // opaque, alpha = 255
.textColor       = ColorHex(0xECECEC),
.overlayColor    = ColorHexA(0x00000020),        // 12.5% black wash
```

- **`ColorHex(0xRRGGBB)`** — three-byte RGB, alpha forced to `255`.
- **`ColorHexA(0xRRGGBBAA)`** — four-byte RGBA, alpha in the bottom byte.

Two macros rather than one because a single `0x1E1E22` hex literal can't disambiguate RGB from RGBA — guessing from magnitude would be fragile. Pick the macro that matches your intent and the call site stays unambiguous.

Both macros are pure preprocessor: they expand to a `CC_Color` compound literal with zero runtime cost, work in headless builds, and don't depend on raylib's own `GetColor` (which returns raylib's `Color` struct, not `CC_Color`).

## Background and overlay

```c
Box("Card",
    .backgroundColor = Color(28, 28, 34, 255),
    .overlayColor    = Color(0, 0, 0, 32))        // 12% black wash over everything
```

- **`.backgroundColor`** — base fill. On an `Image` element, this color acts as a tint on the texture — see [Images](Images).
- **`.overlayColor`** — a translucent color blended over the element **and all its descendants**. Think of it as the "mix" operator in GLSL — useful for dimming a panel without touching each child's colors.

## Corner radius

`.cornerRadius` is a `CC_CornerRadius`. ccompose ships four sugar helpers following the same shape as `PadAll / PadSymmetric / PadOnly`:

| Helper | Meaning |
| --- | --- |
| `RadiusAll(n)` | All four corners = `n`. Use large values (e.g. `999`) for a pill/circle shape on a square element. |
| `RadiusTopBottom(t, b)` | Top corners = `t`, bottom corners = `b`. Cards with a rounded top edge and flat bottom. |
| `RadiusLeftRight(l, r)` | Left corners = `l`, right corners = `r`. |
| `RadiusOnly(.topLeft = ..., .topRight = ..., .bottomLeft = ..., .bottomRight = ...)` | Designated init; unspecified corners default to `0`. |

```c
.cornerRadius = RadiusAll(8)
.cornerRadius = RadiusAll(999)              // pill / circle for square elements
.cornerRadius = RadiusTopBottom(8, 0)       // rounded top, flat bottom
.cornerRadius = RadiusLeftRight(0, 12)      // rounded right side only
.cornerRadius = RadiusOnly(.topLeft = 8, .topRight = 8)
```

## Borders

Borders are configured with `.border = { ... }` — a `CC_BorderElementConfig` with two fields: `.color` (a `CC_Color`) and `.width` (a `CC_BorderWidth`). The width sub-struct has the same Flutter-style sugar as padding:

| Helper | Meaning |
| --- | --- |
| `BorderAll(n)` | `n` pixels on all four sides, no between-children divider. |
| `BorderSymmetric(h, v)` | `h` on left/right, `v` on top/bottom, no between-children divider. |
| `BorderOnly(.left = ..., .right = ..., .top = ..., .bottom = ..., .betweenChildren = ...)` | Designated init; unspecified default to `0`. |

```c
Column("Panel",
       .layout          = { .padding = PadAll(16) },
       .backgroundColor = Color(28, 28, 34, 255),
       .cornerRadius    = RadiusAll(8),
       .border = { .color = Color(60, 60, 70, 255), .width = BorderAll(1) }) {
    Text("panel content", .textColor = Color(236,236,236,255), .fontSize = 14);
}
```

### Border width fields

`CC_BorderWidth` has five fields. The helpers above set the four edges; `.betweenChildren` is reachable only via `BorderOnly` (or a literal struct):

| Field | Effect |
| --- | --- |
| `.left` | Left edge thickness, in px |
| `.right` | Right edge thickness |
| `.top` | Top edge thickness |
| `.bottom` | Bottom edge thickness |
| `.betweenChildren` | Divider thickness between adjacent children |

`.betweenChildren` gives you a "separator" effect without manually inserting spacer elements — Clay draws a line between each pair of siblings, oriented according to the container's layout direction:

```c
Column("List",
       .layout = { .childGap = 0 },    // rows touch each other
       .border = { .color = Color(50, 50, 50, 255),
                   .width = BorderOnly(.betweenChildren = 1) }) {
    Text("Home",     .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("Settings", .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("About",    .textColor = Color(236,236,236,255), .fontSize = 14);
}
```

Borders honor `.cornerRadius` — a rounded-corner element with a border gets a rounded border.

## Images

Image rendering has its own dedicated macro, `Image("id", CC_ImageRef*, ...)`, on its own page. Scale modes (`ImgFill` / `ImgFit` / `ImgCrop`), rounded-corner masking, tinting, and texture loading via `CC_LoadImage` / `CC_UnloadImage` all live there — see [Images](Images).

```c
Texture2D avatar = CC_LoadImage("resources/avatar.png");
/* ... */
Image("Avatar", ImgCrop(&avatar),
      .layout       = {.sizing = {Fixed(64), Fixed(64)}},
      .cornerRadius = RadiusAll(999));
```

## Aspect ratio

`.aspectRatio` forces a width/height ratio:

```c
Box("Video",
    .layout          = { .sizing = { Grow(), Fit() } },
    .aspectRatio     = { .aspectRatio = 16.0f / 9.0f },
    .backgroundColor = Color(0, 0, 0, 255)) { }
```

- The value is **width / height** — `16.0f / 9.0f` gives a landscape 16:9 shape.
- Common values: `1.0f` (square), `16.0f/9.0f`, `4.0f/3.0f`, `9.0f/16.0f` (portrait).
- Pair with an explicit `Grow()` or `Fixed(px)` on one axis so Clay has a stable constraint to drive the other axis from.

## Putting it all together

```c
Box("HeroCard",
    .layout = { .sizing         = { Grow(), Fit() },
                .padding        = PadAll(24),
                .childAlignment = { .x = AlignXCenter(),
                                    .y = AlignYCenter() } },
    .backgroundColor = Color(28, 28, 34, 255),
    .cornerRadius    = RadiusAll(16),
    .border          = { .color = Color(60, 60, 70, 255),
                         .width = { .left = 1, .right = 1,
                                    .top  = 1, .bottom = 1 } },
    .aspectRatio     = { .aspectRatio = 16.0f / 9.0f }) {
    Text("Hello",
         .textColor = Color(255, 255, 255, 255),
         .fontSize  = 42);
}
```
