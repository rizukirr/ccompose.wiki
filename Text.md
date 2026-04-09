# Text

`Text` and `TextN` emit text **leaf** elements. Unlike containers, they are not scoped blocks — they are single statements that add one render command to Clay's layout.

## `Text` vs `TextN`

```c
Text("Hello, world!",
     .textColor = Color(255, 255, 255, 255),
     .fontSize  = 32);

const char *name = user_name();
TextN(name, strlen(name),
      .textColor = Color(220, 220, 220, 255),
      .fontSize  = 16);
```

- **`Text("literal", ...)`** — requires a true string literal. Length is computed at compile time via `sizeof`, and Clay stores the chars pointer with `.isStaticallyAllocated = true` so its measure cache can key on pointer identity for free.
- **`TextN(chars, length, ...)`** — takes a runtime `(chars, length)` pair for dynamic strings: string slices, `snprintf`'d buffers, UTF-8 chunks, tokenized text.

Clay does **not** copy the chars. The pointer must remain valid at least until `Clay_EndLayout()` — i.e. until `CC_End()` returns. Stack buffers inside the current frame's build function are fine; pointers to freed memory are not.

```c
char buf[64];
int len = snprintf(buf, sizeof buf, "FPS: %d", fps);
TextN(buf, len, .textColor = Color(200,200,200,255), .fontSize = 12);
```

## Style fields

Arguments map directly to `Clay_TextElementConfig`:

| Field | Notes |
| --- | --- |
| `.textColor` | `Clay_Color`, 0–255 per channel |
| `.fontId` | slot id from `CC_LoadFont` / `CC_LoadGlobalFont` (default `0` = raylib default font) |
| `.fontSize` | integer pixel size |
| `.letterSpacing` | extra px between glyphs |
| `.lineHeight` | px; `0` means "use the font's natural line height" |
| `.wrapMode` | `CLAY_TEXT_WRAP_WORDS` *(default)*, `CLAY_TEXT_WRAP_NEWLINES`, `CLAY_TEXT_WRAP_NONE` |
| `.textAlignment` | `CLAY_TEXT_ALIGN_LEFT` *(default)*, `CLAY_TEXT_ALIGN_CENTER`, `CLAY_TEXT_ALIGN_RIGHT` |
| `.userData` | arbitrary `void*` forwarded to every text render command |

## Fonts

Slot `0` is always the raylib default font. To use a custom font, call `CC_LoadFont()` **after** `CC_Init()` and pass the returned id as `.fontId`:

```c
int FONT_TITLE = CC_LoadFont("resources/Roboto-Bold.ttf", 42);
if (FONT_TITLE < 0) FONT_TITLE = 0;   // graceful fallback

Text("Dashboard",
     .fontId    = FONT_TITLE,
     .fontSize  = 42,
     .textColor = Color(255,255,255,255));
```

Or set a project-wide default font with `CC_LoadGlobalFont()`:

```c
CC_LoadGlobalFont("resources/Inter-Regular.ttf", 16);

// Uses the global font — no .fontId needed
Text("Status", .fontSize = 16, .textColor = Color(220,220,220,255));

// Explicit override
int FONT_MONO = CC_LoadFont("resources/RobotoMono-Medium.ttf", 14);
Text("code", .fontId = FONT_MONO, .fontSize = 14,
             .textColor = Color(180,180,180,255));
```

### Font-id precedence inside `Text`/`TextN`

1. If `.fontId` is non-zero → explicit value wins.
2. Otherwise → ccompose injects `CC_GetGlobalFontId()`.
3. If no global font was set → falls back to `0` (raylib default font).

This means `.fontId = 0` is treated the same as omitting `.fontId` entirely.

## Wrapping

`.wrapMode` controls how Clay lays out multi-line text:

```c
Text("This is a long block of text that will wrap at word boundaries...",
     .wrapMode  = CLAY_TEXT_WRAP_WORDS,
     .textColor = Color(220,220,220,255),
     .fontSize  = 14);
```

- `CLAY_TEXT_WRAP_WORDS` *(default)* — break at word boundaries, respecting explicit `\n`.
- `CLAY_TEXT_WRAP_NEWLINES` — only break at `\n`, never within a word.
- `CLAY_TEXT_WRAP_NONE` — single line; overflow is handled by the container's `.clip`.

Wrapping requires the text's parent to have a bounded width on the wrap axis. In a `Column`/`Row` with `.sizing = { Grow(), ... }`, the width comes from the grandparent. A `Fit()`-sized parent won't wrap — there's nothing constraining the width.

## Alignment

`.textAlignment` controls the alignment of wrapped lines *within the text block's own bounding box*. To center a text leaf inside its parent container, use the parent's `.layout.childAlignment` instead:

```c
Column("Banner",
       .layout = { .sizing = { Grow(), Fit() },
                   .childAlignment = { .x = AlignCenter() } }) {
    Text("centered by parent alignment",
         .textColor = Color(255,255,255,255),
         .fontSize  = 20);
}
```

## Colors

Text colors use the same `Color(r, g, b, a)` helper as everywhere else in ccompose — 0–255 per channel, alpha included:

```c
Text("error",
     .textColor = Color(230, 80, 80, 255),
     .fontSize  = 14);
```

## Performance notes

- Clay caches text measurements by `(chars-pointer, length, font, size)`. `Text("literal", ...)` gets the best cache behavior because the pointer is stable. `TextN(dynamic_buf, ...)` is recomputed whenever the buffer address changes, which is fine but slightly more expensive.
- Extremely large text blocks can exhaust Clay's measure cache. If you hit `CLAY_ERROR_TYPE_TEXT_MEASUREMENT_CAPACITY_EXCEEDED`, call `Clay_SetMaxMeasureTextCacheWordCount(n)` after `CC_Init()`.
