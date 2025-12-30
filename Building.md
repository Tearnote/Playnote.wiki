## Environment

The code currently targets cross-platform [C++23](https://en.wikipedia.org/wiki/C%2B%2B23). Supported targets are Linux via GCC, and Windows via [clang-cl](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170).

## Dependencies

Required to be installed locally:

- [libpipewire](https://pipewire.org/) ([MIT](https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/master/COPYING)) (Linux-only)

Downloaded via [vcpkg](https://vcpkg.io/) (use the [overlay triplet](https://github.com/Tearnote/Playnote/blob/main/cmake/triplets/x64-windows-static-md.cmake) on Windows):

- [OpenSSL](https://openssl-library.org/) ([Apache](https://github.com/openssl/openssl?tab=Apache-2.0-1-ov-file#readme))
- [ICU](https://icu.unicode.org/) ([Unicode](https://github.com/unicode-org/icu/blob/main/LICENSE))
- [glfw](https://www.glfw.org/) ([zlib](https://www.glfw.org/license.html))
- [Boost](https://www.boost.org/) ([Boost](https://www.boost.org/doc/user-guide/bsl.html))
- [FFmpeg](https://ffmpeg.org/) ([LGPL](https://git.ffmpeg.org/gitweb/ffmpeg.git/blob/HEAD:/LICENSE.md))
- [libarchive](https://www.libarchive.org/) ([New BSD](https://raw.githubusercontent.com/libarchive/libarchive/master/COPYING))
- [Vulkan](https://www.lunarg.com/vulkan-sdk/) libraries ([various licenses](https://vulkan.lunarg.com/software/license/vulkan-1.4.313.0-linux-license-summary.txt))
- [SQLite](https://www.sqlite.org/) ([public domain](https://www.sqlite.org/copyright.html))
- [Zstandard](https://facebook.github.io/zstd/) ([MIT](https://github.com/facebook/zstd/blob/dev/LICENSE))
- [Freetype](https://freetype.org/) (`msdf-atlas-gen` dependency) ([Freetype](https://gitlab.freedesktop.org/freetype/freetype/-/blob/master/docs/FTL.TXT))
- [libpng](https://www.libpng.org/pub/png/libpng.html) (`msdf-atlas-gen` dependency) ([zlib](https://www.libpng.org/pub/png/src/libpng-LICENSE.txt))
- [HarfBuzz](https://harfbuzz.github.io/) ([Old MIT](https://github.com/harfbuzz/harfbuzz?tab=License-1-ov-file#readme))
- [magic_enum](https://github.com/Neargye/magic_enum/tree/master) ([MIT](https://github.com/Neargye/magic_enum/tree/master?tab=MIT-1-ov-file#readme))
- [libassert](https://github.com/jeremy-rifkin/libassert) ([MIT](https://github.com/jeremy-rifkin/libassert?tab=MIT-1-ov-file#readme))
- [mio](https://github.com/vimpunk/mio) ([MIT](https://github.com/vimpunk/mio?tab=MIT-1-ov-file#readme))
- [quill](https://github.com/odygrd/quill) ([MIT](https://github.com/odygrd/quill?tab=MIT-1-ov-file#readme))
- [volk](https://github.com/zeux/volk) ([MIT](https://github.com/zeux/volk?tab=MIT-1-ov-file#readme))
- [libebur128](https://github.com/jiixyj/libebur128) ([MIT](https://github.com/jiixyj/libebur128?tab=MIT-1-ov-file#readme))
- [vk-bootstrap](https://github.com/charles-lunarg/vk-bootstrap) ([MIT](https://github.com/charles-lunarg/vk-bootstrap?tab=MIT-1-ov-file#readme))
- [Dear ImGui](https://github.com/ocornut/imgui) ([MIT](https://github.com/ocornut/imgui?tab=MIT-1-ov-file#readme))
- [implot](https://github.com/epezent/implot) ([MIT](https://github.com/epezent/implot?tab=MIT-1-ov-file#readme))
- [toml++](https://marzer.github.io/tomlplusplus/) ([MIT](https://github.com/marzer/tomlplusplus/blob/master/LICENSE))
- [zpp_bits](https://github.com/eyalz800/zpp_bits) ([MIT](https://github.com/eyalz800/zpp_bits?tab=MIT-1-ov-file))
- [readerwriterqueue](https://github.com/cameron314/readerwriterqueue) ([BSD](https://github.com/cameron314/readerwriterqueue?tab=License-1-ov-file#readme))
- [concurrentqueue](https://github.com/cameron314/concurrentqueue) ([BSD/Boost](https://github.com/cameron314/concurrentqueue?tab=License-1-ov-file#readme))
- [plf::colony](https://github.com/mattreecebentley/plf_colony) ([zlib](https://github.com/mattreecebentley/plf_colony?tab=Zlib-1-ov-file))
- [mimalloc](https://github.com/microsoft/mimalloc) ([MIT](https://github.com/microsoft/mimalloc/blob/main/LICENSE))
- [pkgconf](http://pkgconf.org/) ([MIT-like](https://github.com/pkgconf/pkgconf?tab=License-1-ov-file#readme))

Some of these vcpkg recipes require certain common system packages to be installed; check the output in case of issues.

Downloaded via CMake [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

- [vuk](https://github.com/martty/vuk) ([MIT](https://github.com/martty/vuk?tab=MIT-1-ov-file#readme))
- [Signalsmith Basics](https://github.com/Signalsmith-Audio/basics) ([MIT](https://github.com/Signalsmith-Audio/basics?tab=MIT-1-ov-file#readme))
- [libcoro](https://github.com/jbaldwin/libcoro) ([Apache](https://github.com/jbaldwin/libcoro?tab=Apache-2.0-1-ov-file#readme))
- [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen) ([MIT](https://github.com/Chlumsky/msdf-atlas-gen?tab=MIT-1-ov-file#readme))
- [Slang](https://github.com/shader-slang/slang) (`slangc` compiler binary only) ([Apache](https://github.com/shader-slang/slang?tab=License-1-ov-file#readme))
- [Unifont](https://unifoundry.com/unifont/index.html) ([OFL](https://unifoundry.com/LICENSE.txt))
- [M+ Fonts](https://mplusfonts.github.io/) ([OFL](https://github.com/coz-m/MPLUS_FONTS?tab=OFL-1.1-1-ov-file#readme))
- [Pretendard](https://cactus.tistory.com/306) ([OFL](https://github.com/orioncactus/pretendard/blob/main/LICENSE))

## Building

### Install requirements

Windows

[MSVC Build Tools](https://visualstudio.microsoft.com/downloads/?q=build+tools)
[Git for Windows](https://git-scm.com/install/windows)
[Python](https://www.python.org/downloads/windows/)

Linux (Ubuntu 24.04 example)
```
sudo apt-get install -y build-essential pkg-config ninja-build extra-cmake-modules nasm mono-devel autoconf-archive libpipewire-0.3-dev libglu1-mesa-dev libwayland-dev wayland-protocols libx11-dev libxkbcommon-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev
```

### Clone the repository
```
git clone https://github.com/Tearnote/Playnote
```

### Clone vcpkg next to the Playnote repository

```
git clone https://github.com/microsoft/vcpkg
```

### Bootstrap vcpkg

Windows
```
cd vcpkg
.\bootstrap-vcpkg.bat
```

Linux
```
cd vcpkg
./bootstrap-vcpkg.sh
```

### Configure

Windows
```
cd ../Playnote
cmake -B build -T ClangCL -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static-md -DVCPKG_OVERLAY_TRIPLETS=cmake/triplets
```

Linux
```
cd ../Playnote
cmake -B build -G "Ninja Multi-Config" -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake
```

### Build (can replace `Release` with `Debug` or `RelWithDebInfo`)
```
cmake --build build --config Release
```

### Install
```
cmake --install build --config Release
```

The game files will be located in `build/install/Release`.