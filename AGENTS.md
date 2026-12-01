# AGENTS.md

DDNet: C++20 game client/server (Teeworlds mod). CMake + Ninja build, Rust workspace (mastersrv, masterping, rust-bridge), Python scripts for codegen/style.

## Build

- Configure (dev/debug): `cmake -S . -B build -G Ninja -DDEV=ON -DDOWNLOAD_GTEST=ON`
  - Use `-DDOWNLOAD_GTEST=ON` when system GTest is missing (common locally).
  - `-DDEV=ON` sets Debug by default and speeds up builds.
  - Generate compile commands for clangd if missing: add `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` (writes `build/compile_commands.json`).
- Build everything: `cmake --build build`
- Client-only-ish faster dev: `-DCLIENT=OFF` drops SDL/Curl/etc. when only touching server/base.
- Disable precompiled headers if include errors: `-DPRECOMPILE_HEADERS=OFF` (CI ubuntu-22.04 does this).

## Run

- Server smoke test: `./build/DDNet-Server shutdown` (boots on port 8303, then exits).
- Client needs a display (Vulkan/OpenGL); headless/dummy SDL video drivers cannot create a window.
- `storage.cfg` may be absent; binary falls back to standard paths (`$USERDIR`, `data/`, cwd).

## Tests

- Build + run all unit tests: `cmake --build build --target run_tests_verbose`
- Build test binary only: `cmake --build build --target testrunner`
- Single test: `./build/testrunner --gtest_filter='SuiteName.TestName'` (gtest filter; use `--gtest_list_tests` to discover names).
- Rust tests: `cargo test` in `src/mastersrv`, `src/masterping`, or workspace root.
- Integration tests (slow, need headless client + mastersrv): build headless client, `cp src/mastersrv/target/debug/mastersrv build/headless/`, then `python scripts/integration_test.py --show-full-output --test-mastersrv build/headless`.
- MySQL tests require a local MariaDB/MySQL with DB/user `ddnet`/`thebestpassword` (see docs/BUILDING.md).

## Style / checks

- Auto-fix C++ style: `scripts/fix_style.py` (clang-format 20). Dry run: `scripts/fix_style.py --dry-run`.
- Python: `ruff format` / `ruff check` (config in ruff.toml; 8-space indent, tabs).
- Other CI checks worth running before PR: `scripts/check_header_guards.py`, `scripts/check_standard_headers.py`, `scripts/tidy_alphabetical.py --dry-run`, `scripts/check_config_variables.py`, `scripts/languages/validate.py`.

## Conventions

- Variables/methods/classes: UpperCamelCase, except files under `src/base/` (Teeworlds-style, lowercase).
- Hungarian-ish prefixes only: `m_`, `g_`, `s_`, `p` (pointers), `a` (fixed arrays), `v` (std::vector). No `b`/`i`/`c`.
- Project headers via angle brackets with path: `<base/str.h>`, `<engine/shared/config.h>`. Same-directory headers via quotes. Never `#include "base/..."` (CI rejects).
- C++20, Rust edition 2021, MSRV 1.85.
- After changing cxx version or Rust bridge: `python scripts/generate_rust_bridge.py`.
- Absolute includes / paths: see .clangd for clangd style.

## Layout

- `src/base` low-level utilities (Rust + C++), `src/engine` engine, `src/game` game logic, `src/test` unit tests, `src/mastersrv`/`src/masterping` Rust services, `src/tools` tools.
- `scripts/` Python codegen/style/test helpers; `data/` assets/maps; `docs/` guides.

## Notes

- Precompiled headers on by default (`src/pch.h`); CI ubuntu-22.04 disables them.
- Build artifacts in `build/`; do not commit.
- Compile commands: if `build/compile_commands.json` is missing, reconfigure with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` for clangd completions/diagnostics.
- See docs/CONTRIBUTING.md, docs/BUILDING.md, docs/DEBUGGING.md.
