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