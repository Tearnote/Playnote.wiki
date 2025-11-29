## Environment

The code currently targets cross-platform [C++23](https://en.wikipedia.org/wiki/C%2B%2B23). Supported targets are Linux via GCC, and Windows via [clang-cl](https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild?view=msvc-170).

## Dependencies

These dependencies are required to be installed locally. Remember to install the `-devel` version, if your distribution provides them. On Windows, these dependencies are handled by vcpkg in manifest mode (use the `x64-windows-static` triplet).

- [Boost](https://www.boost.org/) ([Boost](https://www.boost.org/doc/user-guide/bsl.html))
- [OpenSSL](https://openssl-library.org/) ([Apache](https://github.com/openssl/openssl?tab=Apache-2.0-1-ov-file#readme))
- [ICU](https://icu.unicode.org/) ([Unicode](https://github.com/unicode-org/icu/blob/main/LICENSE))
- [Vulkan](https://www.lunarg.com/vulkan-sdk/) libraries ([various licenses](https://vulkan.lunarg.com/software/license/vulkan-1.4.313.0-linux-license-summary.txt))
- [glfw](https://www.glfw.org/) ([zlib](https://www.glfw.org/license.html))
- [FFmpeg](https://ffmpeg.org/) ([LGPL](https://git.ffmpeg.org/gitweb/ffmpeg.git/blob/HEAD:/LICENSE.md))
- [libpipewire](https://pipewire.org/) ([MIT](https://gitlab.freedesktop.org/pipewire/pipewire/-/blob/master/COPYING)) (Linux-only)
- [libarchive](https://www.libarchive.org/) ([New BSD](https://raw.githubusercontent.com/libarchive/libarchive/master/COPYING))
- [HarfBuzz](https://harfbuzz.github.io/) ([Old MIT](https://github.com/harfbuzz/harfbuzz?tab=License-1-ov-file#readme))
- [Freetype](https://freetype.org/) (`msdf-atlas-gen` dependency) ([Freetype](https://gitlab.freedesktop.org/freetype/freetype/-/blob/master/docs/FTL.TXT))
- [libpng](https://www.libpng.org/pub/png/libpng.html) (`msdf-atlas-gen` dependency) ([zlib](https://www.libpng.org/pub/png/src/libpng-LICENSE.txt))

The following dependencies are downloaded via CMake [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

- [libassert](https://github.com/jeremy-rifkin/libassert) ([MIT](https://github.com/jeremy-rifkin/libassert?tab=MIT-1-ov-file#readme))
- [mio](https://github.com/vimpunk/mio) ([MIT](https://github.com/vimpunk/mio?tab=MIT-1-ov-file#readme))
- [quill](https://github.com/odygrd/quill) ([MIT](https://github.com/odygrd/quill?tab=MIT-1-ov-file#readme))
- [volk](https://github.com/zeux/volk) ([MIT](https://github.com/zeux/volk?tab=MIT-1-ov-file#readme))
- [vk-bootstrap](https://github.com/charles-lunarg/vk-bootstrap) ([MIT](https://github.com/charles-lunarg/vk-bootstrap?tab=MIT-1-ov-file#readme))
- [vuk](https://github.com/martty/vuk) ([MIT](https://github.com/martty/vuk?tab=MIT-1-ov-file#readme))
- [Dear ImGui](https://github.com/ocornut/imgui) ([MIT](https://github.com/ocornut/imgui?tab=MIT-1-ov-file#readme))
- [Signalsmith Basics](https://github.com/Signalsmith-Audio/basics) ([MIT](https://github.com/Signalsmith-Audio/basics?tab=MIT-1-ov-file#readme))
- [toml++](https://marzer.github.io/tomlplusplus/) ([MIT](https://github.com/marzer/tomlplusplus/blob/master/LICENSE))
- [magic_enum](https://github.com/Neargye/magic_enum/tree/master) ([MIT](https://github.com/Neargye/magic_enum/tree/master?tab=MIT-1-ov-file#readme))
- [zpp_bits](https://github.com/eyalz800/zpp_bits) ([MIT](https://github.com/eyalz800/zpp_bits?tab=MIT-1-ov-file))
- [readerwriterqueue](https://github.com/cameron314/readerwriterqueue) ([BSD](https://github.com/cameron314/readerwriterqueue?tab=License-1-ov-file#readme))
- [concurrentqueue](https://github.com/cameron314/concurrentqueue) ([BSD/Boost](https://github.com/cameron314/concurrentqueue?tab=License-1-ov-file#readme))
- [Slang](https://github.com/shader-slang/slang) (`slangc` compiler binary only) ([Apache](https://github.com/shader-slang/slang?tab=License-1-ov-file#readme))
- [plf::colony](https://github.com/mattreecebentley/plf_colony) ([zlib](https://github.com/mattreecebentley/plf_colony?tab=Zlib-1-ov-file))
- [msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen) ([MIT](https://github.com/Chlumsky/msdf-atlas-gen?tab=MIT-1-ov-file#readme))

## Building

On Linux, follow the standard CMake build process:

```cmake -G "Ninja Multi-Config" -B build```

```cmake --build build --config Release```

On Windows, I recommend using an IDE like [CLion](https://www.jetbrains.com/clion/) (free for non-commercial use) to set up the clang-cl toolchain (installed via [VS Build Tools](https://visualstudio.microsoft.com/downloads/?q=build+tools#build-tools-for-visual-studio-2022)) with [vcpkg](https://vcpkg.io/en/) integration.

The [GitHub Actions workflows](https://github.com/Tearnote/Playnote/tree/main/.github/workflows) might be of help with setting up the build environment from scratch.