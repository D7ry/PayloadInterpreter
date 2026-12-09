# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) ships a new Address Library format. SKSE refuses plugins
built against older CommonLibSSE-NG with *"must be recompiled for new address library"*.
Rebuilding against **CommonLibSSE-NG 13.1.0** resolves all Address Library IDs and
`BSAnimationGraphEvent` vtable hooks (`Character`/`PlayerCharacter`) on 1.7.x cleanly.

Changes on this branch:

- `CMakeLists.txt`, `src/CMakeLists.txt`: optional `PIE_COMMONLIB_ROOT` to build against
  a CommonLibSSE-NG source checkout with C++23 (leaves original build unchanged when unset).
- `src/main.cpp`: update `SKSEAPI` → `__cdecl`, `v.UsesAddressLibrary()`, `v.UsesNoStructs()`,
  and pass `false` to `SKSE::Init(a_skse, false)` to preserve the custom spdlog sink.
- `src/Utils.cpp`: update `ActorValueOwner::RestoreActorValue(kDamage, ...)` →
  `ModActorValue(kDamage, ...)` for CommonLibSSE-NG 13.x.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`.

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

Tools: LLVM (`clang-cl`, `lld-link`, `llvm-rc`, `llvm-mt`), CMake, Ninja, [xwin](https://github.com/Jake-Shadle/xwin) 0.10.

```bash
xwin --accept-license --arch x86_64 splat --output ./xwin-out \
     --use-winsysroot-style --preserve-ms-arch-notation

git clone https://github.com/alandtse/CommonLibSSE-NG.git
git -C CommonLibSSE-NG checkout --detach 12d61f3c39f7d4ba1b1ab543df2bca0e613dc747
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake

# deps: spdlog (compiled), rapidcsv, xbyak, simpleini, nlohmann/json, DirectXTK (headers)
cmake -S PayloadInterpreter -B pie-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DPIE_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/PayloadInterpreter/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak -I$PWD/simpleini -I$PWD/json/include"
cmake --build pie-build
# -> pie-build/src/PayloadInterpreter.dll
```

Tested live on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), registers
`PIE` and `CPR` payload handlers, and installs NPC/Player animation event hooks cleanly.
