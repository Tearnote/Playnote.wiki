This page features information helpful for understanding and expanding _Playnote_'s codebase.

## External resources

The most important resource for implementing the BMS format is [hitkey's write-up](https://hitkey.nekokan.dyndns.info/cmds.htm). It can be a bit confusing due to machine translation, but the wealth of information is unparalleled.

Other BMS players commonly used by the western community:

- [Lunatic Rave 2](https://lr2.sakura.ne.jp/index2.html): The de-facto golden standard. Old and buggy, but highly respected for single-handedly popularizing BMS.
- [beatoraja](https://github.com/exch-bms2/beatoraja) (and [its western fork](https://github.com/seraxis/lr2oraja-endlessdream)): A newer player written in Java. Introduces some modern features, and is highly customizable.
- [Bemuse](https://bemuse.ninja/): A BMS player for the web. Requires no install and bundles some songs, making it the most accessible way to play BMS thus far.

wcko87's [English beatoraja guide](https://wcko87.github.io/beatoraja-english-guide/) has lots of information about BMS in general, and links to places where one can find songs to play.

## BMS chart pipeline

In _Playnote_, charts are processed through a multi-stage process that can be confusing at first. The intention is to sanitize the data early, cache it in a compact format, and process it into the most optimal form for gameplay.

### 1. BMS file

A file with a `.bms`, `.bme`, `.bml` or `.pms` extension.

The inputs from it are **binary contents** and the **extension** (sometimes required to determine playstyle.)

### 2. Initial processing

The binary contents are heuristically analyzed for the most likely encoding (there's no fully reliable way to know if a BMS uses Shift-JIS or EUC-KR.) It is then converted from it to UTF-8, and line endings are normalized to `LF`.

Outputs are **UTF-8 file contents**, **chart MD5**, and **file extension**.

### 3. Parsing

The file contents are processed line by line. Comments are discarded, remaining lines are split into header and channel commands, and each type of command is tokenized into their standard components. The components aren't checked for validity, but clearly nonsensical commands are discarded.

Outputs are **a stream of header commands and channel commands**, interleaved in file order, **chart MD5**, and **file extension**.

### 4. IR generation

The command stream is consumed by the IR generator, which interprets each individual command type and processes it into a compact binary form. Header names become enum values, slot names become indices. Channel commands are split into individual events. Unknown commands or invalid values are discarded. Control flow is flattened and converted into per-event variable dependencies.

Output is an **IR structure**, containing file metadata and two separate streams of events - **header event stream** and **channel event stream**, both of them in file order. The IR can be serialized to a binary blob and cached, to be used instead of the BMS file when a chart is to be played.

### 5. Chart building

A chart is built by parsing the IR streams. Random variables are determined, and used to filter out control-flow-dependent events. Header events are used to establish definite metadata, and channel events produce notes and measure timing information. Notes are separated into lanes, their vertical positions and timestamps established, and then sorted from earliest. The list of slots actually used by events is enumerated, and a list of requests is built containing all audio, image and video files used by the chart. Finally, metrics are calculated from the finished chart to establish runtime details like note count, loudness, length, BMS feature usage, note density, most common BPM.

The output is an **immutable chart structure**, containing **metadata**, **metrics**, **lanes** and the **BPM and scroll speed timeline**. If the chart doesn't use control flow, then metadata and metrics can be cached to speed up future loading.

### 6. Cursor playback

A cursor can be created for a chart, which tracks overall progress, each lane's state and remaining notes, each audio slot's playback progress and player performance. Cursors optionally generate audio, while progressing a chart's state one sample at a time and interpreting player inputs.

Many cursors to a chart can exist at the same time, for example to implement background tasks like preview rendering. Cursors can be serialized to implement replays, instant seeking or online play.

### 7. Audio player

An audio player registers to the audio device as a sound generator, and can be used to drive a cursor at realtime speed. It advances the cursor as the audio device asks for audio samples, and interpolates chart progress to estimate the exact sample coming out of the speakers right now. It's also responsible for receiving player input events and forwarding them to the cursor.

## Audio latency

One of the goals of *Playnote* is to offer the smallest possible audio latency on every system by default. Here is what it means in detail, determined from personal experience and experimentation.

### Windows

There are many audio APIs available on Windows. Most of them are now wrapped by newer APIs, and the one that makes the most sense to use is [WASAPI](https://learn.microsoft.com/en-us/windows/win32/coreaudio/wasapi). It provides reasonably direct access to either the direct audio device or the system mixer, while being available on every install.

Another alternative is [ASIO](https://www.steinberg.net/developers/), a proprietary API compatible with some high-end audio equipment. It guarantees the lowest latency when supported, but introduces packaging and licensing complications. Most computers would need a compatibility layer like [ASIO4ALL](https://asio4all.org/) to use it, defeating the point as it implements ASIO over WASAPI anyway.

WASAPI offers shared mode and exclusive mode. Shared mode allows other applications in the system to play audio at the same time, mixing them together, but at higher latencies to facilitate the mixing and any system-wide audio effects. In practice, this is around 10-22ms. Exclusive mode, on the other hand, allows an application to stream data directly to the audio device, bypassing the mixer. On the tested machines, it allowed for a 3ms latency. For this reason it's the default audio mode in *Playnote*, with an option to switch to shared if mixing is crucial for the player - for example to join voice chats during gameplay.

### Linux

Linux is infamous for its many audio APIs. At the core is the now-deprecated [OSS](http://www.opensound.com/), which offered direct access to the audio device. [ALSA](https://www.alsa-project.org/wiki/Main_Page), a layer over it, provided a mixer to allow for multiple apps to play audio. [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) then ran as another layer above ALSA, taking over its mixing duties with extra capabilities like network streaming. [JACK](https://jackaudio.org/), an audio server for professional audio, was an alternative for low-latency audio routing. Finally, the most recent newcomer to the scene is [PipeWire](https://pipewire.org/), which aims to be a drop-in replacement for both PulseAudio and JACK with stronger latency guarantees but configuration-free daily usage.

For *Playnote*, the option of choice is PipeWire. It has already been the default preinstalled audio server on every major Linux distribution for some time. PipeWire adjusts its mixer latency dynamically to match the lowest latency requested by any application, so its goals line up perfectly with *Playnote*'s needs. The requested latency is in fact guaranteed, with any other components in the audio chain like system-wide effects using up some of the time budget, preferring to compromise stability of the stream over its latency. Interfacing with PipeWire directly, rather than using a higher-level library or another API it supports, allows us to make these latency requests instead of hoping for our calls to be translated as intended.