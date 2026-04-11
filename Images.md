# Images

`Image` emits an image **leaf** element. Like [Text](Text), it is not a scoped block — it is a single statement that adds one `IMAGE` render command to Clay's layout. The raylib backend draws the texture inside the element's bounding box, honoring corner radius and three content-scale modes.

## The shape

```c
Image("id", CC_ImageRef*, .field = value, ...);
```

- **First argument**: a **string literal** ID, same rules as containers. Pass `""` for anonymous.
- **Second argument**: a `CC_ImageRef *` — a small struct pairing a `Texture2D *` with a scale mode. You almost always build this via one of three sugar macros: `ImgFill`, `ImgFit`, `ImgCrop`.
- **Remaining arguments**: designated initializers on `Clay_ElementDeclaration`. Every Clay field is available — `.layout`, `.cornerRadius`, `.backgroundColor` (as a tint), `.border`, `.floating`, etc.

The string-literal constraint is enforced at compile time, same as the container macros.

## Minimal example

```c
Texture2D avatar = CC_LoadImage("resources/avatar.png");

while (CC_Running()) {
    CC_Begin();
    Row("Header", .layout = {.sizing = {Grow(), Fixed(80)}, .childGap = 12}) {
        Image("Avatar", ImgCrop(&avatar),
              .layout       = {.sizing = {Fixed(64), Fixed(64)}},
              .cornerRadius = RadiusAll(999));

        Column("HeaderText", .layout = {.sizing = {Grow(), Fit()}}) {
            Text("ccompose",
                 .textColor = Color(236,236,236,255), .fontSize = 24);
        }
    }
    CC_End();
}

CC_UnloadImage(avatar);
```

`RadiusAll(999)` saturates to a full circle because the renderer clamps the computed roundness to `1.0` of the element's shorter side. `ImgCrop` preserves the image's aspect ratio and crops overflow — the texture is `736×414` in this example, but it renders as a centered square covering the full `64×64` box.

## Loading a texture

`CC_LoadImage` and `CC_UnloadImage` are thin `CC_*`-namespace wrappers over raylib's `LoadTexture` / `UnloadTexture`. They exist so user code can stay in one namespace end-to-end alongside `CC_LoadFont`.

```c
// In main, after CC_Init():
Texture2D avatar = CC_LoadImage("resources/avatar.png");

// ...use during the frame loop...

// Before CC_Shutdown:
CC_UnloadImage(avatar);
```

Lifetime rules:

- Must be called **after** `CC_Init()` — `LoadTexture` needs raylib's GL context, which is only live after init.
- Must be called **before** `CC_Shutdown()` — same reason.
- On failure raylib returns a zero-id `Texture2D`. Check `tex.id == 0` if you need to distinguish load errors from success.
- Supports any format raylib supports (PNG, JPG, BMP, TGA, GIF, QOI, …).

`CC_LoadImage` / `CC_UnloadImage` are only declared in the raylib backend build (`#ifndef CCOMPOSE_NO_BACKEND`). Headless builds don't see them because `Texture2D` doesn't exist there.

## Content-scale modes

`CC_ImageRef` carries a `CC_ImageScale` enum telling the renderer how the texture should fit inside the element's bounding box:

| Mode | Behavior | CSS analogue |
| --- | --- | --- |
| `CC_IMAGE_FILL` | Stretch to fill the box, aspect ratio ignored | `object-fit: fill` |
| `CC_IMAGE_FIT` | Preserve aspect, shrink to fit inside the box, transparent letterbox margins | `object-fit: contain` |
| `CC_IMAGE_CROP` | Preserve aspect, scale so the image covers the whole box, crop overflow evenly | `object-fit: cover` |

`CC_IMAGE_FILL` is the zero value, so a default-initialized `CC_ImageRef` behaves like the no-aspect-preservation case.

Three sugar macros wrap the three modes so you don't have to type compound literals:

```c
Image("A", ImgFill(&tex), ...);   // stretches to box
Image("B", ImgFit(&tex),  ...);   // contain with letterbox
Image("C", ImgCrop(&tex), ...);   // cover with crop
```

Which one to use:

- **Fill** for icons, backgrounds that should stretch intentionally, anything where the source already matches the box aspect.
- **Fit** for photos where you want to see the whole image no matter what the box shape is — gallery thumbnails, preview panels.
- **Crop** for avatars, cards, hero headers — anywhere the image should fill the slot without letterbox.

## Rounded corners

`Image` honors `.cornerRadius` on all three scale modes. The raylib backend renders rounded images through a cached `RenderTexture2D` with a `BLEND_MULTIPLIED` alpha-mask pass:

1. Look up (or allocate) an RT matching the bounding box, keyed on the Clay element id.
2. Clear the RT; draw a white rounded-rect mask at full size.
3. Switch to `BLEND_MULTIPLIED` and draw the source texture over the mask. Pixels outside the rounded shape multiply by zero and disappear.
4. Blit the RT to the screen at the element's bounding box.

Zero-radius images skip the mask pass and go straight to `DrawTexturePro`. You pay the RT cost only when you actually ask for rounded corners.

The cache is a 32-entry table that evicts stale entries after 120 unused frames and tears down on `CC_Shutdown()`. The cache key is the Clay element id — give rounded images a **stable, non-empty id** whenever possible so the RT is reused across frames. Unstable ids (e.g. ids that change every frame) cause the RT to be reallocated each time.

```c
Image("Avatar", ImgCrop(&avatar),
      .layout       = {.sizing = {Fixed(64), Fixed(64)}},
      .cornerRadius = RadiusAll(999));
```

## Tinting

`.backgroundColor` is interpreted by the raylib backend as a **tint color** on image commands. `Color(255,255,255,255)` is identity (draws the texture unchanged); anything else multiplies into every pixel:

```c
// Red-tinted overlay
Image("ErrorIcon", ImgFit(&icon),
      .layout          = {.sizing = {Fixed(24), Fixed(24)}},
      .backgroundColor = Color(230, 80, 80, 255));
```

An all-zero `.backgroundColor` (the implicit default) is treated as "no tint", not "black" — the renderer falls back to white when all four channels are zero. If you actually want a fully black wash, use `Color(0,0,0,255)`.

## Interaction with other fields

`Image` accepts every `Clay_ElementDeclaration` field the container macros accept — it's just a regular element that happens to have `.image` set internally. Useful combinations:

- **`.layout.sizing`** — Image has no children, so `Fit()` sizing collapses to `0×0`. You **must** give it an explicit size, either `Fixed(...)` on both axes, `Grow()` inside a sized parent, or `.aspectRatio`.
- **`.aspectRatio`** — force the element to a specific ratio (e.g. `16.0f / 9.0f` for a hero card) and pair with `ImgCrop` for a thumbnail slot that never distorts the image.
- **`.border`** — drawn after the image, insetting into the bounding box. Combine with `.cornerRadius` for a framed photo.
- **`.floating`** — stack images as background layers under text, same pattern as the `Box("Card")` example in [Containers](Containers).

## Per-frame ref pool

`ImgFill` / `ImgFit` / `ImgCrop` do **not** expand to compound literals. If they did, the returned pointer's lifetime would be bound to the innermost enclosing block — the body of whatever `Row`/`Column`/`Box` the `Image` call sits in — and Clay would dereference a stale pointer at `CC_End()` time.

Instead, each sugar macro calls `CC_AcquireImageRef()`, which hands out a slot from a 128-entry per-frame pool inside ccompose. The pool resets at the top of every `CC_Begin()`, so every `ImgFill/Fit/Crop` return value is valid for the full duration of the current frame — which is exactly when Clay reads it.

You only need to think about this if you have more than 128 images in a single frame. In that case calls beyond the 128th return `NULL` and `Image()` silently draws nothing. Bump `CC_IMAGE_REF_POOL_SIZE` in `src/ccompose.c` if you need more.

If you want to skip the pool and manage the ref yourself — e.g. you're generating images in a tight inner loop and want a single stack-local — you can build a `CC_ImageRef` directly and pass its address:

```c
CC_ImageRef ref = {&my_texture, CC_IMAGE_CROP};
Image("Thumbnail", &ref,
      .layout = {.sizing = {Fixed(96), Fixed(96)}});
```

Just make sure `ref` lives for the rest of the frame — a function-local in the frame's build function is fine.

## Headless mode

In `CCOMPOSE_NO_BACKEND` builds, `Texture2D`, `CC_ImageRef`, `CC_LoadImage`, and `CC_UnloadImage` are all compiled out. You can still use the `.image.imageData` field directly with any pointer for test purposes — Clay emits an `IMAGE` render command regardless — but there's no renderer to draw it. Smoke tests that want to assert an image command was emitted can pass a sentinel pointer and inspect `Clay_End()`'s render command array.

See [Headless Mode](Headless-Mode) for the general pattern.

## Performance notes

- The rounded-corner mask pass allocates one `RenderTexture2D` per unique rounded image element, **not** per frame. Once cached, a rounded image costs two `DrawTexturePro` calls and one `DrawRectangleRounded` call per frame — comparable to an unrounded image plus a single rounded-rect draw.
- Changing the bounding box of a rounded image (e.g. an animated element that grows) forces the cache to reallocate the RT at the new size. This is cheap but not free; avoid resizing every frame if you can.
- Zero-radius images skip the cache entirely — the fast path is one `DrawTexturePro` call, same as before the feature was added.
- The per-frame `CC_ImageRef` pool has a fixed 128-entry ceiling. At ~16 bytes per entry, it's ~2 KB of BSS that costs nothing to reset.
