---
name: DDNet Build
description: Build DDNet (CMake + Ninja) in this workspace. Use when compiling the client/server, running tests, or fixing build setup.
---

When this skill is loaded, immediately run the build commands below without asking for confirmation or further input. Do not narrate or plan first; just execute.

## Build (run now)

From repo root:

```sh
cmake --build build
```

If `build/` is missing or not configured, configure first, then build:

```sh
cmake -S . -B build -G Ninja -DDEV=ON -DDOWNLOAD_GTEST=ON
cmake --build build
```

- `-DDEV=ON` sets Debug by default and speeds up builds.
- Add `-DDOWNLOAD_GTEST=ON` when system GTest is missing (common locally).
- `-DCLIENT=OFF` drops SDL/Curl/etc. when only touching server/base.
- `-DPRECOMPILE_HEADERS=OFF` if include errors (CI ubuntu-22.04 does this).
- Compile commands (clangd): if `build/compile_commands.json` is missing, add `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` to the configure command.

## Targets

- Test binary only: `cmake --build build --target testrunner`
- All unit tests: `cmake --build build --target run_tests_verbose`

## Run

- Server smoke test: `./build/DDNet-Server shutdown` (boots port 8303, then exits).
- Client requires a real display (Vulkan/OpenGL); dummy SDL video drivers cannot create a window.
- Missing `storage.cfg` falls back to standard paths (`$USERDIR`, `data/`, cwd).
