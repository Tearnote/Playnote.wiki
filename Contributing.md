## Can I contribute?

_Playnote_ is a personal passion project, written in a way that is rather different from most other code out there. Issue reports are appreciated, but any non-trivial pull request I would most likely refactor or rewrite before merging, to maintain style and vision. If you are okay with that, please go ahead.

At this point, the next features to add are decided by the [roadmap](https://github.com/users/Tearnote/projects/4/views/1). However, if you spot any bugs in the current version, please open an issue with a `Bug` label to report it.

## Organization

The codebase is organized into directories as follows:

- [`cmake`](https://github.com/Tearnote/Playnote/tree/main/cmake): CMake includes.
- [`src/preamble`](https://github.com/Tearnote/Playnote/tree/main/src/preamble): A centralized collection of commonly used types and utilities, compiled into a [PCH](https://en.wikipedia.org/wiki/Precompiled_header) and forming the project's standard vocabulary.
- [`src/lib`](https://github.com/Tearnote/Playnote/tree/main/src/lib): Wrappers of external libraries, simplifying their API, standardizing their naming and error handling and minimizing external includes.
- [`src/dev`](https://github.com/Tearnote/Playnote/tree/main/src/dev): Handlers of devices and OS concepts, abstracting OS-specific details.
- [`src/io`](https://github.com/Tearnote/Playnote/tree/main/src/io): File and virtual I/O handling.
- [`src/audio`](https://github.com/Tearnote/Playnote/tree/main/src/audio): Mixing and playback of audio sources.
- [`src/gfx`](https://github.com/Tearnote/Playnote/tree/main/src/gfx): The renderer and graphical components that use it.
- [`src/gpu`](https://github.com/Tearnote/Playnote/tree/main/src/gpu): GPU-side code (shaders.)
- [`src/bms`](https://github.com/Tearnote/Playnote/tree/main/src/bms): Parsing, processing and playback of the BMS format.
- [`src/threads`](https://github.com/Tearnote/Playnote/tree/main/src/threads): The primary threads of execution, and their methods of communication.