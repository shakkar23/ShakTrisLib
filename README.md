# ShakTrisLib

A C++ Tetris engine library for embedding in bots and other game projects. It provides bitboards, pieces and rotation systems, move generation, game state, versus play, and random piece generation.

## Build

Use CMake 3.23+ and a compiler and standard library with C++23 support. Non-MSVC desktop builds use `-march=native`, so compiled binaries target the build machine's CPU.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target ShakTris ShakTrisTest
```

`ShakTris` is the static library target. `ShakTrisTest` is a standalone move-generation/perft experiment in `src/test.cpp`; it is not registered as a CTest suite. With a single-configuration generator:

```sh
./build/src/ShakTrisTest
```

## Embed in another project

Add the repository as a submodule:

```sh
git submodule add https://github.com/shakkar23/ShakTrisLib.git ShakTrisLib
```

Then link the actual exported target, `ShakTris`:

```cmake
add_subdirectory(ShakTrisLib)
target_link_libraries(my_bot PRIVATE ShakTris)
target_compile_features(my_bot PRIVATE cxx_std_23)
```

The library exports `src/` as an include directory:

```cpp
#include "engine/Board.hpp"
#include "engine/Game.hpp"
#include "engine/MoveGen.hpp"
#include "VersusGame.hpp"
```

See [src/test.cpp](src/test.cpp) for board and move-generation examples. Adding the library through CMake also defines the `ShakTrisTest` executable.

## Layout

| Location | Contents |
| --- | --- |
| `src/engine/` | Boards, pieces, game state, rotation systems, and move generation |
| `src/engine/modes/` | TETR.IO Season 1 and Botris mode definitions |
| `src/Move.*` | Move representation and helpers |
| `src/VersusGame.*` | Two-player game logic |
| `src/util/` | Random-number and bit-operation utilities |

## License

See [LICENSE.txt](LICENSE.txt).
