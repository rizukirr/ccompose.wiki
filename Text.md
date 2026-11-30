# Text

`Text` emits a text **leaf** element. Unlike containers, it is not a scoped block — it is a single statement that adds one render command to Clay's layout.

## `Text`

```c
Text("Hello, world!",
     .textColor = Color(255, 255, 255, 255),
     .fontSize  = 32);
```

`Text(str, ...)` accepts any NUL-terminated `const char *` — string literal, stack buffer, or pointer into another string. Internally it routes the string through `CC_StrIntern()`, which copies the bytes into a process-lifetime string pool and hands Clay a stable pointer with `.isStaticallyAllocated = true`. That means:

- Caller buffers do **not** need to outlive the frame — interning copies the bytes.
- String literals get the best cache behavior (the same literal interns to the same pointer).
- Dynamic strings (`snprintf`, slicing, UTF-8 chunks) work out of the box:

```c
char buf[64];
snprintf(buf, sizeof buf, "FPS: %d", fps);
Text(buf, .textColor = Color(200,200,200,255), .fontSize = 12);
```

The intern pool grows as you add new strings — fine for UI labels, not a place to dump megabytes of unique text per frame.

## Style fields

Arguments map directly to `Clay_TextElementConfig`:

| Field | Notes |
| --- | --- |
| `.textColor` | `Clay_Color`, 0–255 per channel |
| `.fontId` | slot id from `CC_LoadFont` (default `0` = raylib default font, or whatever `CC_InitFont` set) |
| `.fontSize` | integer pixel size (default: whatever `CC_InitFont` set, initially `16`) |
| `.letterSpacing` | extra px between glyphs |
| `.lineHeight` | px; `0` means "use the font's natural line height" |
| `.wrapMode` | `CC_TEXT_WRAP_WORDS` *(default)*, `CC_TEXT_WRAP_NEWLINES`, `CC_TEXT_WRAP_NONE` |
| `.textAlignment` | `CC_TEXT_ALIGN_LEFT` *(default)*, `CC_TEXT_ALIGN_CENTER`, `CC_TEXT_ALIGN_RIGHT` |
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

Or promote a loaded font to the project-wide default with `CC_InitFont()`:

```c
int FONT_BODY = CC_LoadFont("resources/Inter-Regular.ttf", 28);
CC_InitFont(FONT_BODY, 16);   // global font id + global default size

// Uses the global font and size — no .fontId, no .fontSize needed
Text("Status", .textColor = Color(220,220,220,255));

// Explicit override
int FONT_MONO = CC_LoadFont("resources/RobotoMono-Medium.ttf", 14);
Text("code", .fontId = FONT_MONO, .fontSize = 14,
             .textColor = Color(180,180,180,255));
```

The two size arguments are independent. `CC_LoadFont`'s `base_size` is the
size the glyph atlas is **rasterized** at — raise it for text that renders
large, so it stays crisp. `CC_InitFont`'s `base_size` is the size text
**renders** at when a `Text()` call omits `.fontSize`.

### Font-id precedence inside `Text`

1. If `.fontId` is non-zero → explicit value wins.
2. Otherwise → ccompose injects `CC_GetGlobalFontId()`.
3. If no global font was set → falls back to `0` (raylib default font).

This means `.fontId = 0` is treated the same as omitting `.fontId` entirely.

### Default font size

`.fontSize` of `0` (or omitted) falls back to `CC_GetGlobalFontSize()`, which starts at `CC_DEFAULT_FONT_SIZE` (`16`, defined in `include/ccompose.h`) and is changed by the second argument to `CC_InitFont()`. Set `.fontSize` explicitly when you care; rely on the default for ad-hoc labels.

## Wrapping

`.wrapMode` controls how Clay lays out multi-line text:

```c
Text("This is a long block of text that will wrap at word boundaries...",
     .wrapMode  = CC_TEXT_WRAP_WORDS,
     .textColor = Color(220,220,220,255),
     .fontSize  = 14);
```

- `CC_TEXT_WRAP_WORDS` *(default)* — break at word boundaries, respecting explicit `\n`.
- `CC_TEXT_WRAP_NEWLINES` — only break at `\n`, never within a word.
- `CC_TEXT_WRAP_NONE` — single line; overflow is handled by the container's `.clip`.

Wrapping requires the text's parent to have a bounded width on the wrap axis. In a `Column`/`Row` with `.sizing = { Grow(), ... }`, the width comes from the grandparent. A `Fit()`-sized parent won't wrap — there's nothing constraining the width.

## Alignment

`.textAlignment` controls the alignment of wrapped lines *within the text block's own bounding box*:

- `CC_TEXT_ALIGN_LEFT` *(default)*: lines start at the left edge.
- `CC_TEXT_ALIGN_CENTER`: each line is centered.
- `CC_TEXT_ALIGN_RIGHT`: lines end at the right edge.

```c
Text("Line one\nA longer line two",
     .textAlignment = CC_TEXT_ALIGN_CENTER,
     .textColor     = Color(220,220,220,255),
     .fontSize      = 16);
```

The effect is only visible when the block has lines of different lengths, from wrapping or from explicit `\n`. To center a text leaf inside its parent container, use the parent's `.layout.childAlignment` instead:

```c
Column("Banner",
       .layout = { .sizing = { Grow(), Fit() },
                   .childAlignment = { .x = AlignXCenter() } }) {
    Text("centered by parent alignment",
         .textColor = Color(255,255,255,255),
         .fontSize  = 20);
}
```

## Colors

Text color comes from a **global default** that you can override per-call.

Set the project-wide default once with `CC_SetGlobalFontColor()` (defaults to `ColorHex(0xFFFFFF)`):

```c
CC_SetGlobalFontColor(ColorHex(0xDCDCDC));   // global default

Text("Status", .fontSize = 14);                            // uses global (220,220,220,255)
Text("error",  .fontSize = 14, .textColor = Color(230, 80, 80, 255));   // per-call override
```

Per-call `.textColor` wins over the global. See [Lifecycle](Lifecycle#int-cc_setglobalfontcolorcc_color-color) for the global color API.

## Performance notes

- Clay caches text measurements by `(chars-pointer, length, font, size)`. Because `Text(...)` routes every string through `CC_StrIntern`, two calls with the *same content* always see the same interned pointer — so a `snprintf`'d `"FPS: 60"` hits the same cache entry as the literal `"FPS: 60"`. New content (one new value per frame) misses the cache and gets measured fresh; that's expected and cheap.
- Extremely large text blocks can exhaust Clay's measure cache. If you hit `CLAY_ERROR_TYPE_TEXT_MEASUREMENT_CAPACITY_EXCEEDED`, call `Clay_SetMaxMeasureTextCacheWordCount(n)` after `CC_Init()`.
