# Progress

Two leaf macros for showing how far along something is. Like [Spacer & Divider](Spacer-and-Divider), they take no ID and no child block, and they are safe to use in loops.

```c
LinearProgress(0.4f);                        // bar, 40% full
LinearProgress(CC_PROGRESS_INFINITE);        // bar, animated, unknown length
CircularProgress(0.75f);                     // ring, 75% full
CircularProgress(CC_PROGRESS_INFINITE);      // ring, animated
```

## The value

The first argument is required. It is a `float` from `0` to `1`.

| Value | Result |
| --- | --- |
| `0` | Empty track |
| `0` to `1` | Filled to that fraction |
| Above `1` | Clamped to full |
| `CC_PROGRESS_INFINITE`, or any negative value | Animated indicator for work of unknown length |

The infinite animation runs off the backend clock. You keep no state and call nothing per frame beyond the macro itself.

```c
if (download.total > 0)
    LinearProgress((float)download.done / download.total);
else
    LinearProgress(CC_PROGRESS_INFINITE);
```

## `LinearProgress`

A horizontal bar with rounded ends.

```c
LinearProgress(ratio,
               .length     = 240,
               .thickness  = 6,
               .color      = Color(111, 173, 162, 255),
               .trackColor = Color( 36,  38,  46, 255));
```

| Option | Meaning | Default |
| --- | --- | --- |
| `.length` | Track width in pixels | Grows to fill the parent's width |
| `.thickness` | Track height in pixels | `4` |
| `.color` | Fill color | The global font color |
| `.trackColor` | Track color | `.color` at 25% of its alpha |

With the default `.length` the bar grows like `HDivider()`, so put it in a parent that has a width (a `Column` with `Grow()` or `Fixed()` sizing). Inside a `Fit()`-width parent with nothing else to size it, a growing bar has no width to fill.

In infinite mode a segment 30% of the track wide sweeps left to right every 1.5 seconds.

The bar is plain layout: a track element with a fill sized by `Percent()`. It emits ordinary rectangle commands, so it works in [headless mode](Headless-Mode) too. The headless clock is fixed at 0, so an infinite bar there shows only its track.

## `CircularProgress`

A ring that fills clockwise from 12 o'clock.

```c
CircularProgress(ratio,
                 .size       = 48,
                 .thickness  = 5,
                 .color      = Color(111, 173, 162, 255),
                 .trackColor = Color( 36,  38,  46, 255));
```

| Option | Meaning | Default |
| --- | --- | --- |
| `.size` | Diameter in pixels | `40` |
| `.thickness` | Stroke width in pixels | `4` |
| `.color` | Arc color | The global font color |
| `.trackColor` | Color of the full ring behind the arc | `.color` at 25% of its alpha |

In infinite mode a 90 degree arc turns once per second.

The ring is painted with raylib through the same slot pool as [`Draw`](Custom-Drawing), so it needs the raylib backend. In headless mode it reserves its `.size` square in the layout and draws nothing.

## Recipes

### Bar with a label

```c
Column("Upload", .layout = { .sizing = { Fixed(260), Fit() }, .childGap = 6 }) {
    Text("Uploading 3 of 8", .fontSize = 14);
    LinearProgress(3.0f / 8.0f);
}
```

### Spinner next to text

```c
Row("Loading", .layout = { .childGap = 10,
                           .childAlignment = { .y = AlignYCenter() } }) {
    CircularProgress(CC_PROGRESS_INFINITE, .size = 18, .thickness = 2);
    Text("Loading", .fontSize = 14);
}
```

## Gotchas

- **Fixed animation speed.** The sweep and rotation periods are not configurable.
- **No vertical bar.** `LinearProgress` is horizontal only.
- **Flat stroke ends.** The ring's arc ends are square, not rounded.
- **Ring pool limit.** Rings share the per-frame draw-slot limit with `Draw` elements. Past that limit a ring reserves its space and draws nothing.
- **Zero means empty, not hidden.** `LinearProgress(0)` still draws its track. Skip the call if you want nothing on screen.
