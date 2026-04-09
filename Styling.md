# Styling

Visual surface fields are set as top-level members of the element declaration — they live alongside `.layout`, not nested inside it. This page covers backgrounds, corner radius, borders, images, and aspect ratio.

## Colors

`Color(r, g, b, a)` constructs a `Clay_Color` with 0–255 channels, alpha included:

```c
Color(18, 18, 20, 255)    // opaque near-black
Color(255, 0, 0, 128)     // translucent red
```

It's a compound-literal macro, so it's usable anywhere a `Clay_Color` is expected — element declarations, text styles, borders, overlays. There's no separate `CC_Color` constructor; the type alias `CC_Color` is a typedef of `Clay_Color`.

## Background and overlay

```c
Box("Card",
    .backgroundColor = Color(28, 28, 34, 255),
    .overlayColor    = Color(0, 0, 0, 32))        // 12% black wash over everything
```

- **`.backgroundColor`** — base fill. If you also set `.image`, this color acts as a tint on the image.
- **`.overlayColor`** — a translucent color blended over the element **and all its descendants**. Think of it as the "mix" operator in GLSL — useful for dimming a panel without touching each child's colors.

## Corner radius

`.cornerRadius` is a `Clay_CornerRadius`. Uniform radius via `RadiusAll`:

```c
.cornerRadius = RadiusAll(8)
.cornerRadius = RadiusAll(999)    // pill / circle for square elements
```

Per-corner control by writing the literal directly:

```c
.cornerRadius = (Clay_CornerRadius){
    .topLeft     = 8,
    .topRight    = 8,
    .bottomLeft  = 0,
    .bottomRight = 0,
}
```

## Borders

Borders are configured with `.border = { ... }` — a `Clay_BorderElementConfig`:

```c
Column("Panel",
       .layout          = { .padding = PadAll(16) },
       .backgroundColor = Color(28, 28, 34, 255),
       .cornerRadius    = RadiusAll(8),
       .border = {
           .color = Color(60, 60, 70, 255),
           .width = { .left = 1, .right = 1, .top = 1, .bottom = 1 },
       }) {
    Text("panel content", .textColor = Color(236,236,236,255), .fontSize = 14);
}
```

### Border width fields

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
       .border = {
           .color = Color(50, 50, 50, 255),
           .width = { .betweenChildren = 1 },
       }) {
    Text("Home",     .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("Settings", .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("About",    .textColor = Color(236,236,236,255), .fontSize = 14);
}
```

Borders honor `.cornerRadius` — a rounded-corner element with a border gets a rounded border.

## Images

Images piggy-back on any container via `.image`. The payload is an opaque `void *` that the renderer interprets — in the bundled raylib backend that's a `Texture2D *`.

```c
Box("Avatar",
    .layout          = { .sizing = { Fixed(64), Fixed(64) } },
    .backgroundColor = Color(255, 255, 255, 255),   // tint (white = identity)
    .image           = { .imageData = &avatar_texture },
    .cornerRadius    = RadiusAll(999)) {            // circular mask
}
```

Loading a `Texture2D` with raylib is unchanged — ccompose re-exposes raylib's full API:

```c
Texture2D avatar = LoadTexture("resources/avatar.png");
SetTextureFilter(avatar, TEXTURE_FILTER_BILINEAR);
// ...use as .imageData = &avatar...
UnloadTexture(avatar);   // before CC_Shutdown
```

Notes:

- The `.imageData` pointer must remain valid until `CC_End()` returns for the frame that used it.
- `.backgroundColor` tints the image — `Color(255,255,255,255)` draws it unchanged; `Color(255,128,128,255)` tints red.
- `.image` turns the element into an `IMAGE` render command. Children are still laid out normally — you can stack text on top of an image by using `Box("...", .image = ..., ...)` with children inside the block, or use the [Floating](Floating) pattern for overlays.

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
                .childAlignment = { .x = AlignCenter(),
                                    .y = AlignMiddle() } },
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
