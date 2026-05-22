# Containers

Containers are the scoped-block building primitive of ccompose. This page covers `Column`, `Row`, `Box`, and the generic `Element` — all four expand to the same underlying single-iteration `for` loop that opens a Clay element, runs your block as its children, and closes the element on exit.

## The shape

```c
Column("id", .field = value, ...) { children }
Row(   "id", .field = value, ...) { children }
Box(   "id", .field = value, ...) { children }
Element(direction, "id", .field = value, ...) { children }
```

- **First argument**: an ID — any `const char *` (string literal, stack buffer, `snprintf`'d string). The pointer is interned via `CC_StrIntern` and hashed into a Clay element id. Pass `""` for anonymous elements — Clay still generates an internal ID for layout bookkeeping, but you can't target `""` from `Clay_OnHover`, `Clay_PointerOver`, scroll-offset persistence, or floating `.parentId` anchoring.
- **Remaining arguments**: designated initializers on Clay's own `Clay_ElementDeclaration` struct. **Every Clay field is available** — ccompose doesn't wrap or rename anything.

Ids hash by content, not by pointer identity — two source sites passing the same `const char *` contents address the same element. Inside loops, format unique ids per iteration with `snprintf` (or fall back to Clay's `CLAY_IDI("row", i)` + raw `CLAY({ ... })` if you want index-offset hashing for free).

## Column

`Column("id", ...)` lays out children top-to-bottom (`CLAY_TOP_TO_BOTTOM`). Children are separated by `.layout.childGap` pixels.

```c
Column("Sidebar",
       .layout = { .sizing   = { Fixed(220), Grow() },
                   .padding  = PadAll(16),
                   .childGap = 8 },
       .backgroundColor = Color(28, 28, 34, 255),
       .cornerRadius    = RadiusAll(8)) {
    Text("Home",     .textColor = Color(236,236,236,255), .fontSize = 16);
    Text("Settings", .textColor = Color(236,236,236,255), .fontSize = 16);
    Text("About",    .textColor = Color(236,236,236,255), .fontSize = 16);
}
```

Common patterns:

```c
// Fill the screen and center children both axes
Column("Root",
       .layout = { .sizing = { Grow(), Grow() },
                   .childAlignment = { .x = AlignCenter(),
                                       .y = AlignMiddle() } }) { ... }

// Scrollable list
Column("List",
       .layout = { .sizing = { Grow(), Fixed(280) }, .childGap = 4 },
       .clip   = { .vertical = true, .childOffset = { 0, scroll_y } }) { ... }
```

## Row

`Row("id", ...)` lays out children left-to-right (`CLAY_LEFT_TO_RIGHT`). Use `.layout.childAlignment.y = AlignMiddle()` to vertically center them within the row's height.

```c
Row("Toolbar",
    .layout = { .sizing         = { Grow(), Fixed(40) },
                .padding        = PadAll(8),
                .childGap       = 12,
                .childAlignment = { .y = AlignMiddle() } }) {
    Text("File", .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("Edit", .textColor = Color(236,236,236,255), .fontSize = 14);
    Text("View", .textColor = Color(236,236,236,255), .fontSize = 14);
}
```

Two-pane layout:

```c
Row("Main", .layout = { .sizing = { Grow(), Grow() } }) {
    Column("Nav",
           .layout = { .sizing = { Fixed(240), Grow() } }) { ... }
    Column("Content",
           .layout = { .sizing = { Grow(), Grow() } }) { ... }
}
```

## Box

`Box("id", ...)` is a direction-neutral container (internally `CLAY_TOP_TO_BOTTOM`). The name signals "direction doesn't matter here" and is idiomatic for two patterns:

### 1. Single-child decoration / frame

The child fills the box and the box carries the styling. For image content, use the dedicated [`Image`](Images) leaf macro instead of stuffing `.image` into a Box:

```c
Image("Avatar", ImgCrop(&avatar_tex),
      .layout       = { .sizing = { Fixed(64), Fixed(64) } },
      .cornerRadius = RadiusAll(999));
```

For non-image decoration (a colored badge, a bordered frame), Box still applies:

```c
Box("Badge",
    .layout          = { .sizing = { Fixed(24), Fixed(24) } },
    .backgroundColor = Color(230, 80, 80, 255),
    .cornerRadius    = RadiusAll(999)) {
    Text("!", .textColor = Color(255,255,255,255), .fontSize = 14);
}
```

### 2. Stacked / overlay children

Each child opts into `.floating` so it's taken out of normal flow and layered on top:

```c
Box("Card",
    .layout          = { .sizing = { Grow(), Fixed(220) } },
    .backgroundColor = Color(28, 28, 34, 255),
    .cornerRadius    = RadiusAll(12)) {

    // background image layer
    Image("CardBg", ImgCrop(&bg_texture),
          .layout   = { .sizing = { Grow(), Grow() } },
          .floating = { .attachTo = CLAY_ATTACH_TO_PARENT, .zIndex = 0 });

    // foreground text layer
    Column("CardText",
           .layout   = { .padding = PadAll(16) },
           .floating = { .attachTo = CLAY_ATTACH_TO_PARENT, .zIndex = 1 }) {
        Text("Title",
             .textColor = Color(255,255,255,255),
             .fontSize  = 24);
    }
}
```

See [Floating](Floating) for attach modes.

## Element — the generic form

`Element(direction, "id", ...)` is what `Column`, `Row`, and `Box` are built on. Reach for it when you need to pick the layout direction at runtime:

```c
Element(orientation == VERTICAL ? CLAY_TOP_TO_BOTTOM : CLAY_LEFT_TO_RIGHT,
        "Toolbar",
        .layout = { .childGap = 8 }) {
    /* children */
}
```

## Available declaration fields

Every field on `Clay_ElementDeclaration` is available via designated initializers. See [Layout](Layout), [Styling](Styling), [Scroll & Clip](Scroll), and [Floating](Floating) for the details of each sub-struct.

- `.layout` — sizing, padding, gap, alignment, direction *(direction is overwritten by `Column`/`Row`/`Box` to guarantee the shape)*
- `.backgroundColor`, `.overlayColor`, `.cornerRadius`
- `.image` *(use the [`Image`](Images) leaf macro instead of writing `.image` on a container)*, `.custom`
- `.floating`, `.clip`, `.aspectRatio`, `.border`
- `.userData` — arbitrary `void*` forwarded to every render command generated by this element

## Nesting and shadowing

Container macros use `__COUNTER__` to generate a unique scope variable per call site, so nested blocks don't trigger `-Wshadow` at arbitrary depth:

```c
Column("A") {
    Row("B") {
        Box("C") {
            Column("", .layout = { .childGap = 4 }) {
                Text("deep",
                     .textColor = Color(255,255,255,255),
                     .fontSize  = 12);
            }
        }
    }
}
```

## Control-flow caveats

The container macros expand to a `for` loop with a single iteration:

```c
for (CC_Scope s = CC_OpenElement(...); s.active; CC_CloseScope(&s)) { /* body */ }
```

This has two consequences you need to be aware of:

### 1. `break` leaves a dangling open element

A plain `break` exits the loop **without** running the close step, which leaves an unbalanced open element in Clay's internal stack. Clay will report `CLAY_ERROR_TYPE_UNBALANCED_OPEN_CLOSE` at end-of-layout.

**If you need early exit:**

- Use `continue` — it runs the loop's step clause, closing the element cleanly.
- Wrap the block in a helper function and `return` from there — the scope variable is destroyed when the function returns, which closes the element via the for-loop step.

```c
// Bad: leaves Column open
Column("X") {
    if (fail) break;   // ← Clay error
    Text("ok", ...);
}

// Good: continue skips remaining children but closes cleanly
Column("X") {
    if (fail) continue;
    Text("ok", ...);
}
```

### 2. Don't put a container as the unbraced body of an `if` / `while` / `else`

The macro expands to a statement that wants its own scope. Wrap in `{ ... }` if you need that shape:

```c
// Bad:
if (show_sidebar) Column("Sidebar") { Text("Menu", ...); }

// Good:
if (show_sidebar) {
    Column("Sidebar") { Text("Menu", ...); }
}
```

## ID guidance

Use **stable, non-empty** IDs for elements that need any of:

- hover / click detection via `CC_Hovered` / `CC_Clicked` / `Clay_PointerOver` / `Clay_OnHover`
- scroll-offset persistence across frames
- floating `.parentId` anchoring
- sticky layout identity across frames (so layout transitions animate correctly, if you do that)

Use `""` for throwaway containers where none of those apply. Clay still hashes an internal ID for layout bookkeeping — the visual result is identical either way.

For runtime-generated IDs (e.g. list rows with per-item indices), format the id with `snprintf` and pass it like any other string — the ccompose macros accept any `const char *`:

```c
for (int i = 0; i < count; ++i) {
    char id[24];
    snprintf(id, sizeof id, "row-%d", i);
    Column(id, .layout = { ... }) { /* ... */ }
}
```

If you'd rather hash by `(label, index)` without formatting, fall back to Clay's `CLAY_IDI("row", i)` + raw `CLAY({ ... })` blocks.

For pure layout filler (gaps, separators) that doesn't need hover, click, or scroll identity, prefer the anonymous leaf macros — see [Spacer & Divider](Spacer-and-Divider). They avoid the duplicate-ID error you'll hit if you reuse a literal like `"Spacer"` across components.
