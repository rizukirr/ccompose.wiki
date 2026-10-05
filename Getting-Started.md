# Getting Started

This page walks through building ccompose from source, running the demo, and writing your first program. If something doesn't work, check [Troubleshooting](Troubleshooting).

## Requirements

- **CMake 3.23 or later**
- **A C compiler with C11 support** — GCC, Clang, MSVC all work. C17 / C23 are also supported via `-DCCOMPOSE_C_STANDARD=17` or `23`.
- **raylib 5.5** *(optional)* — if raylib is already installed via your package manager or vcpkg, CMake picks it up. Otherwise ccompose downloads and builds it automatically via `FetchContent`.

## Build — Linux / macOS

```bash
cmake -S . -B build
cmake --build build
```

If CMake can't find an installed raylib, it fetches raylib 5.5 from GitHub. On Linux you'll need X11/GL development headers for that source build to succeed:

```bash
# Debian / Ubuntu
sudo apt install libgl1-mesa-dev libx11-dev libxrandr-dev \
                 libxinerama-dev libxcursor-dev libxi-dev

# Fedora
sudo dnf install mesa-libGL-devel libX11-devel libXrandr-devel \
                 libXinerama-devel libXcursor-devel libXi-devel
```

If you'd rather use a distro package (faster configure, no source fetch):

```bash
sudo apt install libraylib-dev    # Debian/Ubuntu (if available)
brew install raylib               # macOS
```

## Build — Windows

The smoothest path is [vcpkg](https://vcpkg.io):

```bat
vcpkg install raylib:x64-windows

cmake -S . -B build ^
  -DCMAKE_TOOLCHAIN_FILE=%VCPKG_ROOT%/scripts/buildsystems/vcpkg.cmake ^
  -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build --config Debug
```

If you skip vcpkg entirely, CMake will fetch raylib 5.5 from GitHub and build it. MSVC alone is enough — no extra system packages required on Windows.

## Headless build (no window, no raylib)

Useful for CI, unit tests, or anywhere without a display:

```bash
cmake -S . -B build -DCCOMPOSE_BACKEND_RAYLIB=OFF
cmake --build build
```

This skips the raylib backend entirely and defines `CCOMPOSE_NO_BACKEND` for consumers. The `ccompose_demo` target is not built in this mode. See [Headless Mode](Headless-Mode) for what changes at runtime.

## Running the demo

```bash
# Linux / macOS
./build/examples/ccompose_demo

# Windows (multi-config)
./build/examples/Debug/ccompose_demo.exe
```

Close the window or press `ESC` to quit.

## Running the tests

ccompose ships with a headless smoke test (CTest):

```bash
ctest --test-dir build --output-on-failure
```

## CMake options

| Option | Default | Effect |
| --- | --- | --- |
| `CCOMPOSE_BACKEND_RAYLIB` | `ON` | Build the bundled raylib backend. Turn off for headless builds. |
| `CCOMPOSE_BUILD_EXAMPLES` | `ON` when top-level | Build the `ccompose_demo` target. |
| `CCOMPOSE_BUILD_TESTS` | `ON` when top-level | Build the smoke test and register it with CTest. |
| `CCOMPOSE_WARNINGS_AS_ERRORS` | `OFF` | Promote compiler warnings on ccompose's own TU to errors (`-Werror` / `/WX`). Vendored Clay + raylib renderer are unaffected — they build with `-w`. |
| `CCOMPOSE_INSTALL` | `ON` when top-level | Generate install rules + CMake package config so consumers can `find_package(ccompose)`. Off-by-default when used as a subproject. |
| `CCOMPOSE_TARGET_WEB` | `OFF` | Emscripten / web target. Configures the raylib build for the browser; pair with the emcc toolchain file. |
| `CCOMPOSE_C_STANDARD` | `11` | Language standard (`11`, `17`, `23`). |
| `CCOMPOSE_RAYLIB_VERSION` | `5.5` | Tag to fetch from `raysan5/raylib` when `find_package(raylib)` fails. |

## Your first program

```c
#include "ccompose.h"

int main(void) {
    CC_SetWindow(960, 640, "My first ccompose app");
    CC_SetBackground(Color(18, 18, 20, 255));
    CC_Init();

    while (CC_Running()) {
        CC_Begin();

        Column("Root",
               .layout = { .sizing = { Grow(), Grow() },
                           .padding = PadAll(24),
                           .childGap = 12 }) {

            Text("Hello, ccompose!",
                 .textColor = Color(236, 236, 236, 255),
                 .fontSize  = 32);

            Row("Toolbar",
                .layout = { .childGap = 8,
                            .childAlignment = { .y = AlignYCenter() } }) {
                Text("File", .textColor = Color(200,200,200,255), .fontSize = 14);
                Text("Edit", .textColor = Color(200,200,200,255), .fontSize = 14);
                Text("View", .textColor = Color(200,200,200,255), .fontSize = 14);
            }
        }

        CC_End();
    }

    CC_Shutdown();
    return 0;
}
```

Link against the `ccompose` CMake target:

```cmake
add_executable(my_app main.c)
target_link_libraries(my_app PRIVATE ccompose::ccompose)
```

Or if you're vendoring ccompose as a subdirectory:

```cmake
add_subdirectory(third_party/ccompose)
target_link_libraries(my_app PRIVATE ccompose::ccompose)
```

## Next steps

- [Lifecycle](Lifecycle) — `CC_Init`, `CC_Begin`, `CC_End`, fonts, error handlers
- [Containers](Containers) — `Column`, `Row`, `Box`, `Element` and how they nest
- [Interaction](Interaction) — add clickable `Button`s with hover feedback
- [Progress](Progress) — show a progress bar or ring, with a value or animated
