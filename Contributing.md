## Can I contribute?

_Playnote_ is a personal passion project, written in a way that is rather different from most other code out there. Issue reports are appreciated, but any non-trivial pull request I would most likely refactor or rewrite before merging, to maintain style and vision. If you are okay with that, please go ahead.

## Organization

The codebase is organized into directories as follows:

- [`cmake`](https://github.com/Tearnote/Playnote/tree/main/cmake): CMake includes.
- [`src/preamble`](https://github.com/Tearnote/Playnote/tree/main/src/preamble): A centralized module export of commonly used types and utilities, forming the project's standard vocabulary.
- [`src/macros`](https://github.com/Tearnote/Playnote/tree/main/src/macros): Headers for utilities that absolutely have to be preprocessor macros.
- [`src/lib`](https://github.com/Tearnote/Playnote/tree/main/src/lib): Module wrappers of external libraries, simplifying their API and standardizing their naming and error handling.
- [`src/dev`](https://github.com/Tearnote/Playnote/tree/main/src/dev): Handlers of devices and OS concepts.
- [`src/io`](https://github.com/Tearnote/Playnote/tree/main/src/io): File and virtual I/O handling.
- [`src/gfx`](https://github.com/Tearnote/Playnote/tree/main/src/gfx): Graphics rendering subsystem.
- [`src/gpu`](https://github.com/Tearnote/Playnote/tree/main/src/gpu): GPU-side code (shaders).
- [`src/bms`](https://github.com/Tearnote/Playnote/tree/main/src/bms): Parsing, processing and playback of the BMS format.
- [`src/threads`](https://github.com/Tearnote/Playnote/tree/main/src/threads): The primary threads of execution, and their communication methods.