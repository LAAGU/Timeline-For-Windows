<div align="center">

<img src="assets/icon.png" width="96" alt="Timeline logo" />

# Timeline

**A fast, free media player, screen recorder and streaming app for Windows.**<br/>
Seek previews, frame-accurate trimming, one-key clips, scenes with your webcam, going live on Twitch, YouTube and Kick, and watching together in sync.<br/>
<sub>New: a Gallery, a picture viewer and upload to YouTube. Also ProRes and DTS playback, audio tracks, several captures in one scene, 10-bit and constant quality, stream delay, and four looks. Still tiny: an 8 MB download.</sub>

[![Latest release](https://img.shields.io/github/v/release/LAAGU/Timeline-For-Windows?label=latest&color=0099ff&style=flat-square)](../../releases/latest)
[![Installer downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Ftimeline.softwaretrinkets.com%2Fapi%2Fbadge%2Fdownloads&style=flat-square)](../../releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-2b2b33?style=flat-square)
![Free](https://img.shields.io/badge/price-free-30d158?style=flat-square)

<a href="../../releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-0099ff?style=for-the-badge" alt="Download for Windows" height="36" /></a>
&nbsp;
<a href="https://timeline.softwaretrinkets.com"><img src="https://img.shields.io/badge/Website-17171f?style=for-the-badge" alt="Website" height="36" /></a>

<br/>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/screenshots/player-light.webp" />
  <img src="assets/screenshots/player-dark.webp" alt="Timeline playing a video, with the file list on the right" width="100%" />
</picture>

[Lighter in 2.0](#-lighter-in-20) · [Player](#-player) · [Gallery](#-gallery-and-pictures) · [Recorder](#-recorder) · [Scenes](#-scenes) · [Performance](#-performance-tab) · [Streaming](#-streaming) · [Watch together](#-watch-together) · [Shortcuts](#-keyboard-shortcuts) · [Privacy](#-privacy) · [FAQ](#-faq)

</div>

---

## ✨ Highlights

|  |  |  |
|---|---|---|
| 🖼️ **Seek previews**<br/><sub>Hover the timeline to see that moment before you jump.</sub> | ✂️ **Trim, crop and join**<br/><sub>Frame-accurate trims, any crop shape, clips joined into one. No editor needed.</sub> | ⚡ **One-key clips**<br/><sub>Always keeps the last seconds ready. <kbd>Alt</kbd>+<kbd>F10</kbd> saves them.</sub> |
| 🔴 **GPU screen recording**<br/><sub>NVIDIA, AMD and Intel encoders: H.264, H.265 and AV1.</sub> | 👥 **Watch together**<br/><sub>A 6-digit code, synced playback and chat. No upload.</sub> | 🪶 **Tiny and light**<br/><sub>An 8 MB download. 2-3x less memory than 1.x.</sub> |
| 📊 **Best settings for my PC**<br/><sub>Recorder settings picked for your graphics card and screen.</sub> | 🎮 **Game benchmark**<br/><sub>Your game's exact FPS, what Timeline costs it, and why frames drop.</sub> | 🆓 **Free**<br/><sub>No account, no ads, nothing else to install.</sub> |
| 📺 **Streams and free TV**<br/><sub>Any video or stream link, or thousands of free channels.</sub> | 💬 **Captions online**<br/><sub>Find captions for the video you're watching. No account needed.</sub> | 🎨 **Caption style**<br/><sub>Your colour, size, font, outline and background.</sub> |
| 📡 **Go live**<br/><sub>Stream to Twitch, YouTube, Kick or any RTMP server, on your graphics card.</sub> | 🔀 **Multistream**<br/><sub>One stream to several services at once, encoded only once.</sub> | 🔑 **Sign in, no keys**<br/><sub>Sign in with Twitch or YouTube and set your title right in Timeline.</sub> |
| 🎥 **Scenes**<br/><sub>Up to four screens or windows at once, with your webcam, text, alerts and playlists on top.</sub> | 🎚️ **Microphone filters**<br/><sub>Noise suppression and a noise gate, with Hear myself to check them.</sub> | 🌀 **Transitions**<br/><sub>Fade, swipe, slide, luma wipe, stinger or track matte between scenes.</sub> |
| 🗂️ **Gallery and pictures**<br/><sub>Videos and pictures by day, and a viewer for JPG to camera RAW and PSD.</sub> | ⬆️ **Upload to YouTube**<br/><sub>Title, thumbnail and schedule, from inside Timeline. Pause and resume.</sub> | 🕘 **Recent, one click away**<br/><sub>The Open button offers what you opened lately.</sub> |
| 🎞️ **Plays ProRes, DTS and old films**<br/><sub>No codec pack. Old DivX films start at once with Play now.</sub> | 🗣️ **Audio and subtitle tracks**<br/><sub>Switch a film's language with one key; Timeline remembers it.</sub> | 🪟 **Four looks and liquid glass**<br/><sub>Sharp, Tidy, Soft or Classic, dark or light, with your own accent colour.</sub> |

---

## 🪶 Lighter in 2.0

Timeline 2.0 is rebuilt on a much lighter base (Tauri and Rust instead of Electron and ffmpeg). Everything is still here; it just takes far less from your PC. Updating from 1.x is automatic and keeps your settings.

The numbers below were measured on 2.0. Today, with everything added since, Timeline 2.8 is **about 8 MB** to download and **about 26 MB** installed.

|  | 1.4.4 (Electron + ffmpeg) | **2.0 (Tauri)** |
|---|---|---|
| Download | about 260 MB | **about 5 MB** |
| Installed size | almost 1 GB | **about 14 MB** |
| Memory, idle | 179 MB | **108 MB** |
| Memory while recording | 499 MB | **162 MB** |
| CPU while recording | 1.1 % | **0.2 %** |
| Trim 60 s of video | **8.8 s** (16.5 % CPU) | 11.2 s (1.4 % CPU) |
| Compress to 50 MB | 11.1 s | 11.4 s |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/memory-dark.png" />
  <img src="assets/perf/memory-light.png" alt="Memory used per task: 1.4.4 versus 2.0" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/cpu-dark.png" />
  <img src="assets/perf/cpu-light.png" alt="CPU used per task: 1.4.4 versus 2.0" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/time-dark.png" />
  <img src="assets/perf/time-light.png" alt="Time taken per task: 1.4.4 versus 2.0" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/data-moved-dark.png" />
  <img src="assets/perf/data-moved-light.png" alt="Data moved per second while capturing: 1.4.4 versus 2.0" width="100%" />
</picture>

<details>
<summary><b>More charts: GPU, and memory / CPU over each task</b></summary>
<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/gpu-dark.png" />
  <img src="assets/perf/gpu-light.png" alt="GPU used per task: 1.4.4 versus 2.0" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/memory-over-time-dark.png" />
  <img src="assets/perf/memory-over-time-light.png" alt="Memory over each task: 1.4.4 versus 2.0" width="100%" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/perf/cpu-over-time-dark.png" />
  <img src="assets/perf/cpu-over-time-light.png" alt="CPU over each task: 1.4.4 versus 2.0" width="100%" />
</picture>
</details>

<details>
<summary><b>How it was measured</b></summary>
<br/>

- **PC:** Ryzen 7 7800X3D (16 threads), RTX 5070, 32 GB, Windows 11. Both versions built for release and run one after the other with fresh settings, 3 runs each (the charts show the middle one; the "over each task" charts show a single run).
- **Same settings in both:** H.264 on the RTX 5070, 60 fps, 15 Mb/s. Test video: 2 minutes, 1920x1080, 60 fps.
- **Tasks:** idle; trim 60 s of the video (frame-exact in both); compress the video to 50 MB ("Medium" preset in both); record a window playing the video for 60 s; clipping for 60 s, then save a 30 s clip.
- **What counts:** every process each version runs (1.4.4: its window and helper processes, recorder service and ffmpeg; 2.0: the app and its window). Memory = private memory, as Task Manager shows it. CPU = share of all 16 threads. GPU = the busiest engine. "Data moved" = what the processes read and write, including the pipes between them: 1.4.4 passes every raw frame from its capture helper to ffmpeg, while 2.0 keeps frames on the graphics card. It is not disk load: the disk stayed 1-2 % busy in both.
</details>

---

## 🎬 Player

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/seek-preview.webp" alt="A preview picture above the seek bar" /><br/><sub><b>Seek previews:</b> hover the timeline for a picture of that moment.</sub></td>
    <td width="50%"><img src="assets/screenshots/trim.webp" alt="The trim bar with two handles and the Save trim panel" /><br/><sub><b>Trimming:</b> drag the handles, name the file, Save trim.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/crop.webp" alt="The Crop tool: a 9:16 frame over the video, with the shapes Free, Original, 16:9, 9:16, 1:1, 4:3 and 4:5" /><br/><sub><b>Crop:</b> any shape, or 16:9, 9:16, 1:1, 4:3 and 4:5.</sub></td>
    <td width="50%"><img src="assets/screenshots/join.webp" alt="The Join tool: three clips in order, with their total length and a Fast copy badge" /><br/><sub><b>Join:</b> clips one after another in a new file, with no quality loss when they match.</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/youtube-upload.webp" alt="Upload to YouTube in the Compress and upload row: the account, title, who can watch and made for kids, beside the playing video" width="50%" /><br/><sub><b>Upload to YouTube:</b> pick the account, the title and who can watch, right beside the video.</sub></td>
  </tr>
</table>

- **Plays what you have:** MP4, MKV, WebM, AVI, MOV, M4V and WMV, recordings from OBS and camcorders (TS, M2TS, MTS) and DVD video (VOB, MPG), plus MP3, WAV, OGG, AAC, M4A, FLAC, Opus and WEBA.
- **ProRes** from DaVinci Resolve, Final Cut and cameras plays with Timeline's own decoder: exact seeking, nothing written to disk.
- **Dolby Digital** (AC-3 and E-AC-3) and **DTS** sound up to 5.1 play without a codec pack. DTS-HD plays through its standard DTS sound.
- **Old films** (DivX, Xvid, WMV, MPEG-2): Timeline asks first. **Play now** converts while you watch and saves nothing; **Make playable copy** keeps a copy, which you can pause, resume or cancel. When a file really can't play, Timeline tells you why.
- **Audio and subtitle tracks:** pick the language in the player's settings, or press <kbd>B</kbd> for the next one. Each film remembers your pick, and your preferred languages are set once in Settings → Media.
- **Seek previews:** 20 pictures per video, made in the background (they can be switched off), for AV1 and VP9 too, even without Microsoft's extensions.
- **Edit tools** in the player's settings, each opening beside the video. The original file is never changed:
  - **Trim** frame-accurately (or Fast trim without re-encoding) as the original format, MP4, MKV or MOV, or keep just the sound as M4A, MP3 or WAV.
  - **Crop** to any shape, or to 16:9, 9:16, 1:1, 4:3 or 4:5.
  - **Join** up to 50 videos or audio files into one: matching files with no quality loss, others converted to match the first.
  - **Cut out** as many parts as you like by dragging over them on the timeline; the rest is joined.
  - **Picture** (brightness, contrast, saturation, colour, zoom, turn, mirror, fades), **this frame** as a full-size picture, and **GIF** with a size estimate.
- **Playback speed** from 0.1x to 16x, **frame stepping**, jump to 10%…100% with the number keys, fullscreen, and **picture-in-picture** in a small window that stays on top.
- **Captions** (SRT and VTT) with a delay setting, **found online** for the video you're watching (from OpenSubtitles, in your languages, no account needed), and your own **caption style**: colour, size, font, outline, shadow and background.
- **Streams and free TV:** paste any video or stream link (MP4, HLS `.m3u8` and more), or browse thousands of free channels by country, category or language, each with a green / yellow / red dot showing how fast its server answers. Old broadcast channels (MPEG-2, HEVC, Dolby sound) are converted on your graphics card and play a few seconds behind live without stopping; a **sound sync** setting fixes channels whose sound is off.
- **Compress** a video to a target size with your graphics card's encoder (NVIDIA, AMD, Intel) or Windows' own, and **upload** it to Gofile to get a link, or to YouTube.
- **Upload to YouTube:** in the Upload section, with the YouTube account you sign in with for streaming. Set the title, who can watch (Private unless you change it) and whether it's made for kids; description, tags, category, **thumbnail** and **schedule** are optional. **Pause and resume**, also after a restart. YouTube allows custom thumbnails on verified channels only.
- **Ambient mode:** a soft glow of the video's colours behind the player.
- **File list** with thumbnails, filters and sorting; rename or delete files from its menu. Open files from Explorer, or make Timeline your default player.
- **Recent folders** behind the **Open** button, or recent files too if you choose, with Explorer below.
- **Four looks:** Sharp, Tidy, Soft and Classic, each in dark or light (or following Windows), with your own corners, spacing, accent colour and interface size.
- **Glass controls:** the player's controls are liquid glass that bends the video at its edges and catches the light. Pick *Subtle*, *Liquid* or *Frosted*, tune it yourself, or turn it off. The picture is never changed.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/audio-tracks.webp" alt="The Audio track list in the player settings: English, Japanese and French" /><br/><sub><b>Audio tracks:</b> every language in the film, remembered per file.</sub></td>
    <td width="50%"><img src="assets/screenshots/play-now.webp" alt="An old AVI film that needs a copy, with Play now, Make playable copy and Not now" /><br/><sub><b>Old films:</b> play now with nothing saved, or make a copy.</sub></td>
  </tr>
</table>

<details>
<summary><b>See the player settings</b></summary>
<br/>
<img src="assets/screenshots/player-settings.webp" alt="The player settings on liquid glass: auto play, ambient mode, playback speed, edit and advanced" />
</details>

---

## 🌄 Gallery and pictures

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/gallery.webp" alt="The Gallery tab: videos and pictures from two folders, grouped by day, with search and filters in a bar at the bottom" /><br/><sub><b>Gallery:</b> your videos and pictures by day, with search and filters at the bottom.</sub></td>
    <td width="50%"><img src="assets/screenshots/picture-viewer.webp" alt="The picture viewer showing a waterfall, with the filmstrip and the zoom, turn, copy and folder buttons under it" /><br/><sub><b>Picture viewer:</b> zoom, turn and a filmstrip, with a soft light in the picture's colours.</sub></td>
  </tr>
</table>

- **Gallery:** a tab with your videos and pictures in one place, by day. It shows what is in your recent folders, Timeline's recording, clip and snapshot folders, and Windows' Videos and Pictures folders. Open folders inside it, **search**, filter by **format** and **size**, sort, and **delete** (to the Recycle Bin, or for good after a question).
- **Picture viewer:** JPG, PNG, GIF, WebP, AVIF, HEIC, JPEG XL, TIFF, SVG, camera RAW, Photoshop PSD and more (HEIC, JPEG XL and RAW need a free Microsoft Store extension on some PCs). **Zoom**, **turn** the view, step through the folder with a **filmstrip**, and an **ambient light** in the picture's colours. Your picture files are only read, never changed.
- **Open pictures from Windows:** you can pick Timeline in Windows as the app that opens pictures. It never takes them over by itself.

---

## 🔴 Recorder

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/recorder.webp" alt="The Recorder tab: a preview of a sea cliff with a title and an alert on it, the audio mixer beside it, and Scenes, Sources and Controls under it" /><br/><sub><b>The Recorder:</b> the preview, the mixer beside it, and Scenes, Sources and Controls (Record, Go live, Save clip) under it.</sub></td>
    <td width="50%"><img src="assets/screenshots/recorder-clips.webp" alt="The Clips tab with clip lengths from 15 seconds to 5 minutes" /><br/><sub><b>Clipping:</b> choose how far back a clip goes.</sub></td>
  </tr>
</table>

- **Record** a whole display, one window, any fullscreen window, or **up to four of them in one scene**, encoded on your graphics card (NVIDIA, AMD or Intel: H.264, H.265 and AV1 where the card supports them), or with Windows' own H.264 encoder on the CPU. Captured frames stay on the graphics card all the way to the file.
- **Clipping (replay buffer):** turn on **Clipping** and Timeline keeps the last 15 seconds to 5 minutes on disk (or any length from 5 s to 10 min). <kbd>Alt</kbd>+<kbd>F10</kbd> saves a clip instantly, without re-encoding. Recording and clipping can run at the same time, and you can **change settings while clipping is on**: they apply right away and the footage already kept stays.
- **Presets** hold your whole setup (scenes, sources, transitions, recording and stream settings) and switch with one click from the preview's bar. On a weaker PC, the **Performance**, **Low** and **Lowest** profiles are one click away.
- **Follows your window:** one window is followed when its title changes, and records black while it's closed, never your desktop. **Automatic** capture switches to the other method by itself if one stops working, even mid-recording.
- **Sound sources:** add speakers, microphones, or only the programs you pick (your game and Discord, say), mixed or each on its own track. The **audio mixer** beside the preview has a meter, volume and mute for every sound, and each can have its own **mute hotkey**.
- **Microphone:** **noise suppression** and a **noise gate**, with **Hear myself** to check them (off until you turn them on), and **push-to-talk** for each microphone with its own keys (hold, or press to switch). Sound changes apply at once, even while recording or live.
- **Quality:** constant or variable bitrate, or a **constant quality** that spends bits only where the picture needs them. **Extra quality** and **10-bit** HEVC or AV1 where your card supports them. HDR screens are recorded the way they look.
- **Files:** **MKV** (survives crashes) or **MP4**, or an MP4 made for you when an MKV recording ends. Long recordings can be **split** by time or size.
- **Runs from the tray** with the window closed, can start with Windows and start clipping by itself, and can move to the tray by itself when unused.
- **Safe:** crash recovery for unfinished recordings, a disk-space guard, and automatic resume after a lock screen or sleep. If your graphics card or its driver crashes, Timeline saves the recording and goes on recording, clipping and streaming with the processor.
- **Pop-up notifications** with buttons (*Open clip*, *Show in folder*) and their own sound, shown over borderless and windowed games but never in your recordings. A **reminder** asks whether you're still recording or live after an hour (you choose when, or turn it off).
- **Live preview** of what is being recorded, and Timeline's own CPU, memory and GPU use. A small **usage window** splits it by feature.

<details>
<summary><b>See the quality settings and the usage window</b></summary>
<br/>
<img src="assets/screenshots/recording-quality.webp" alt="The Video tab: Encoding with Constant quality, and Recording files with MKV, MP4 and splitting" />
<br/><br/>
<img src="assets/screenshots/usage-window.webp" alt="The usage window: CPU, memory and GPU for each part of Timeline" width="420" />
</details>

### 🎥 Scenes

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/scene-map.webp" alt="The Scene map: four scenes joined by arrows, each arrow labelled with its transition" /><br/><sub><b>Scene map:</b> a transition for each pair of scenes.</sub></td>
    <td width="50%"><img src="assets/screenshots/mic-filters.webp" alt="Microphone filters: a level meter, noise suppression, noise gate and Hear myself" /><br/><sub><b>Microphone filters:</b> noise suppression, a noise gate and Hear myself.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/several-captures.webp" alt="A scene with two captured windows side by side, each with its own strip in the mixer" /><br/><sub><b>Several captures:</b> up to four screens or windows, each with its own sound.</sub></td>
    <td width="50%"><img src="assets/screenshots/playlist.webp" alt="Media playlist settings: four songs with shuffle, repeat, speed and volume" /><br/><sub><b>Playlists:</b> videos or music in a scene, in order or shuffled.</sub></td>
  </tr>
</table>

- **Scenes:** make several, each with its own captures (up to four) and sound, and switch between them while you record, clip or stream, with a click or each scene's own hotkey.
- **Sources:** **cameras** (webcams, capture cards and virtual cameras, several at once), **web pages** (alerts, chat and widgets), **text** in any font on your PC or one you import, **images**, **colours**, **videos, music and playlists** (0.25x to 2x speed), and **audio capture** of one program (Windows 11, or Windows 10 build 20348 and later).
- **Arrange them in the preview:** drag to move, pull the handles to resize, hold <kbd>Alt</kbd> to crop, press **Fit to screen**, and turn with the round handle.
- **Hidden from viewers:** a source marked this way (notes, a chat you read) shows only in your preview, never in recordings, clips or the stream.
- **Transitions:** Cut, Fade, Fade to colour, Swipe, Slide, Luma wipe, Stinger and Track matte. The **Scene map** sets one for each pair of scenes.

### 📊 Performance tab

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/screenshots/performance-settings.webp" alt="Best settings for my PC: each suggested setting with the reason" width="374" /><br/><sub><b>Best settings for my PC:</b> each setting with the reason; nothing changes until you apply it.</sub></td>
    <td width="50%" align="center"><img src="assets/screenshots/performance-benchmark.webp" alt="Benchmark results: average and low FPS, stutters, what Timeline used, frame rate drops with their cause" width="374" /><br/><sub><b>Benchmark:</b> exact FPS, stutters, what Timeline used, and why frames dropped.</sub></td>
  </tr>
</table>

- **Best settings for my PC** looks at your graphics card, screen, CPU and memory, and suggests the encoder, preset, frame rate, resolution and bitrate that record well without slowing your games, each with the reason. If your PC struggles, pick a profile: **Performance** (720p 30 fps), **Low** (540p 30 fps) or **Lowest** (480p 24 fps).
- **Benchmark:** start it (or press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> in game), play, and stop. Timeline reads your game's exact frame times (Windows asks once for administrator rights), measures what Timeline itself used, and explains every drop: Timeline, a busy CPU or GPU, or the game itself. Each drop names its likely cause (CPU full, a driver stall, disk loading, power saving or heat, graphics memory) with a tip, and the causes are ranked. Graphs show **what else was running** on your PC (CPU, graphics card, memory and disk per app) and your PC's limits; click a drop to see exactly what ran at that moment. That part stays on your PC and is never sent. Copy the results as text, open them as a graph, or send them to the developer with a note.

<details>
<summary><b>See the benchmark graph</b></summary>
<br/>
<img src="assets/screenshots/benchmark-graph.webp" alt="The benchmark graph: frame rate, every frame's time, and the CPU / GPU load on one time line, with drops and Timeline's actions marked" />
</details>

---

## 📡 Streaming

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/streaming-account.webp" alt="Settings, Streaming page, Account tab: service, server, stream key and Sign in with Twitch" /><br/><sub><b>Where to stream:</b> pick a service and sign in, or paste a stream key.</sub></td>
    <td width="50%"><img src="assets/screenshots/streaming-multistream.webp" alt="The Multistream tab: YouTube and Kick added next to Twitch, with the upload they need" /><br/><sub><b>Multistream:</b> add more services; the upload they need is shown.</sub></td>
  </tr>
</table>

- **Go live** on **Twitch**, **YouTube**, **Kick** or any **RTMP / RTMPS** server with one click beside Record, or <kbd>Alt</kbd>+<kbd>F8</kbd> from anywhere. The stream is encoded on your graphics card like your recordings; when its settings match your recording's, one encode feeds both.
- **Sign in with Twitch or YouTube** instead of copying a stream key, and keep several accounts and your own RTMP servers to pick from. Set your Twitch title, category, tags and language, or your YouTube broadcast's title, description, privacy, category, latency and **thumbnail**, in Timeline: they're sent when you go live. The calendar button next to Go live lists your **scheduled YouTube broadcasts**, and can schedule or delete them. Twitch has a **test stream** that viewers don't see; on YouTube, pick *Private* to try it out.
- **Multistream:** send the same stream to several services at once (for example Twitch, YouTube and Kick). Your PC encodes it once; each service gets its own connection, so if one has trouble, the others keep going.
- **Settings that fit each platform:** bitrate, keyframes, size and frame rate follow each platform's published limits (the strictest one when you multistream), with a plain warning before anything would get your stream cut. *I know what I'm doing* unlocks them.
- **Your scenes go live:** switch scenes with a transition, or pick another window or display, without restarting. Sound, the microphone and push-to-talk change live too.
- **For a weak connection:** Timeline can lower the bitrate instead of dropping frames, and raises it again when the connection is fine. A **stream delay** holds the stream back against stream sniping.
- **Live status:** time live, upload speed, dropped frames and a health dot, per service when you multistream; speed and drops also sit in the Controls box's title. A lost connection reconnects by itself.
- Everything lives on its own **Streaming** page in Settings, one click from the top of the recorder's **Video** tab.

<details>
<summary><b>See the quality settings and a live stream</b></summary>
<br/>
<img src="assets/screenshots/streaming-quality.webp" alt="The stream's Settings tab: size, frame rate, bitrate and keyframes, locked to Twitch's limits" />
<br/><br/>
<img src="assets/screenshots/streaming-live.webp" alt="The recorder while recording and live: Stop recording and End stream with their times, and the upload speed" />
</details>

---

## 👥 Watch together

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/watch-host.webp" alt="The Host dialog: name, password, how others reach you, session options" /><br/><sub><b>Host:</b> pick a name, an optional password and how guests connect.</sub></td>
    <td width="50%"><img src="assets/screenshots/watch-together.webp" alt="A session with the chat panel and the session code" /><br/><sub><b>Watch:</b> everyone on the same second, with chat beside the video.</sub></td>
  </tr>
</table>

- **Host** the open video and share a **6-digit code** (optional password) or an invite link `timeline://join/<code>`.
- **In sync:** play, pause, seek and speed follow everyone. The host decides whether everyone can control playback or only the host.
- **Your own language:** in a film with several audio tracks, everyone picks their own.
- **Chat and a session log** (who paused, seeked, joined, left), shared captions and seek previews, and per-person network numbers.
- **The host is in charge:** kick, ban and unban, and pause everyone while someone is loading.
- **No upload:** the video streams from the host's PC, through automatic UPnP, the **Internet** option (Cloudflare's free tunnel, no router settings), your own tunnel address (playit.gg, ngrok) or the same network. Every viewer needs Timeline.

---

## ⚙️ Settings

<img src="assets/screenshots/settings.webp" alt="The Settings window on its General page, with the four looks" />

One window with **General, Media, Recorder, Streaming, Cache, Logs** and **About**: the look, start-up and closing behaviour, notifications, the default player, every hotkey, a **cache manager** that shows what Timeline stores and clears it, readable logs for bug reports (and a button to send a problem report to the developer), and the release notes.

**Go back a version:** if an update doesn't suit you, Settings → About can go back to the version before it, and return to the latest whenever you like.

<details>
<summary><b>See the four looks</b></summary>
<br/>
<img src="assets/screenshots/looks.webp" alt="Timeline's four looks: Classic, Tidy, Soft and Sharp" />
</details>

---

## ⚡ Keyboard shortcuts

Every shortcut can be changed in Settings. Recorder shortcuts can also be a **single key** (<kbd>F1</kbd> to <kbd>F24</kbd>, <kbd>Insert</kbd>, <kbd>Home</kbd>, <kbd>Page Up</kbd> …), and the key keeps working in your game or browser too.

| Player | | Recorder (work anywhere) | |
|---|---|---|---|
| <kbd>Space</kbd> | Play / pause | <kbd>Alt</kbd>+<kbd>F11</kbd> | Start recording |
| <kbd>←</kbd> <kbd>→</kbd> | Skip 10 s | <kbd>Alt</kbd>+<kbd>F12</kbd> | Stop recording |
| <kbd>Ctrl</kbd>+<kbd>←</kbd> <kbd>→</kbd> | One frame back / forward (<kbd>Shift</kbd>: two) | <kbd>Alt</kbd>+<kbd>F10</kbd> | Save a clip |
| <kbd>↑</kbd> <kbd>↓</kbd> | Volume | <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>B</kbd> | Start / stop a benchmark |
| <kbd>1</kbd> … <kbd>9</kbd>, <kbd>0</kbd> | Jump to 10% … 100% | <kbd>Alt</kbd>+<kbd>F8</kbd> | Go live / end the stream |
| <kbd>M</kbd> · <kbd>F</kbd> · <kbd>Shift</kbd>+<kbd>P</kbd> | Mute · Fullscreen · Picture-in-picture | | |
| <kbd>D</kbd> · <kbd>A</kbd> | Next · Previous file | **Anywhere in Timeline** | |
| <kbd>B</kbd> · <kbd>C</kbd> | Next audio track · Captions | <kbd>Ctrl</kbd>+<kbd>G</kbd> · <kbd>Ctrl</kbd>+<kbd>1</kbd> · <kbd>Ctrl</kbd>+<kbd>2</kbd> | Gallery · Media · Recorder |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Player settings | | |

---

## 📦 Download

1. Get the installer from the **[latest release](../../releases/latest)** (or the [website](https://timeline.softwaretrinkets.com)).
2. Run it. That's all: everything Timeline needs is in the 8 MB installer (about 26 MB installed).
3. Timeline updates itself from GitHub releases, and shows what's new after each update. On 1.x? It moves to 2.x by itself and keeps your settings.

**Requires** Windows 10 or 11.

---

## 🔒 Privacy

Your files, recordings and clips **stay on your PC**. Watch together streams from the host to the people in the session (through Cloudflare's tunnel if the host picks the Internet option), and the chat is never stored.

Timeline can share **anonymous usage data** to find bugs and decide what to improve. You can switch it off in **Settings → About → Usage data**.

| Sent | Never sent |
|---|---|
| App version, Windows build, processor architecture, rounded RAM | Your name, PC name or IP address |
| Time zone and language | File names, folders or anything you play or record |
| How often features are used (counts only) | Web addresses or e-mail addresses |
| Grouped error messages, with file paths removed | |

**Upload to YouTube:** only when you press *Upload to YouTube*, the video you picked and the details you filled in go straight from your PC to YouTube, with your own sign-in.

**Captions online:** a search sends only the video's file name and a fingerprint to OpenSubtitles, never the video, and only when you press *Search*. **Streams** play straight from the channel's own server.

**Streaming:** your scene (what you capture, plus any cameras, web pages and other sources not hidden from viewers) goes only to the services you picked, while you're live. Stream keys and Twitch / YouTube sign-ins are kept encrypted on your PC for your Windows account, and never written to logs or problem reports. Timeline talks to Twitch and YouTube only for what you ask (your key, title and category, and your YouTube broadcasts with their thumbnail and schedule).

**Problem reports and benchmarks** are sent to the developer only when you press *Send* (Settings → Logs, Recorder → Performance), with file names, paths and e-mail addresses removed first. If Timeline crashed or froze, the next start prepares a report there; it is still sent only when you press *Send*.

**Notices:** the short notices shown in the title bar are fetched when Timeline opens and about every 15 minutes.

---

## 📚 Guides

Step-by-step guides for every feature are on the website:

- [Save the last 30 seconds of gameplay with one key](https://timeline.softwaretrinkets.com/blog/save-the-last-30-seconds-of-gameplay-on-windows)
- [Record your screen with GPU encoding](https://timeline.softwaretrinkets.com/blog/record-your-screen-on-windows-with-gpu-encoding)
- [Watch videos together with friends](https://timeline.softwaretrinkets.com/blog/watch-videos-together-with-friends-on-windows)
- [Trim a video frame-accurately](https://timeline.softwaretrinkets.com/blog/trim-a-video-on-windows-frame-accurately)
- [Add your webcam, text and alerts with scenes](https://timeline.softwaretrinkets.com/blog/add-a-webcam-text-and-alerts-with-scenes)
- [Noise suppression and a noise gate for your microphone](https://timeline.softwaretrinkets.com/blog/noise-suppression-and-noise-gate-for-your-microphone)
- [Crop and join videos](https://timeline.softwaretrinkets.com/blog/crop-and-join-videos-on-windows)
- [Schedule YouTube live broadcasts and set a thumbnail](https://timeline.softwaretrinkets.com/blog/schedule-youtube-live-broadcasts-and-set-a-thumbnail)
- [Record several screens or windows in one scene](https://timeline.softwaretrinkets.com/blog/record-several-screens-or-windows-in-one-scene)
- [Better recording quality: constant quality, 10-bit and own tracks](https://timeline.softwaretrinkets.com/blog/screen-recording-quality-10-bit-constant-quality)
- [Play DTS, Dolby Digital and old films](https://timeline.softwaretrinkets.com/blog/play-dts-dolby-digital-and-old-films-on-windows)
- [Play ProRes MOV files](https://timeline.softwaretrinkets.com/blog/play-prores-mov-files-on-windows)
- [Choose audio and subtitle tracks](https://timeline.softwaretrinkets.com/blog/choose-audio-and-subtitle-tracks-windows-video-player)
- [Stream delay and automatic bitrate](https://timeline.softwaretrinkets.com/blog/stream-delay-and-automatic-bitrate)
- [Go back to the previous version](https://timeline.softwaretrinkets.com/blog/go-back-to-the-previous-version-of-timeline)
- [What's new from 2.4 to 2.8](https://timeline.softwaretrinkets.com/blog/timeline-2-8-whats-new-since-2-3)
- [Every feature, in one page](https://timeline.softwaretrinkets.com/blog/timeline-features-complete-guide)

---

## ❓ FAQ

<details>
<summary><b>Is Timeline really free?</b></summary>
<br/>
Yes. No paywalls, no ads, no account.
</details>

<details>
<summary><b>Does it work on macOS or Linux?</b></summary>
<br/>
Not yet. Timeline is made for Windows 10 and 11.
</details>

<details>
<summary><b>Where are my recordings and clips saved?</b></summary>
<br/>
By default in a <code>Timeline</code> folder inside your Videos folder. You can change both folders in the Recorder's <b>More</b> tab.
</details>

<details>
<summary><b>A recorder hotkey does nothing.</b></summary>
<br/>
Another program (often a GPU overlay, which can use <kbd>Alt</kbd>+<kbd>F10</kbd>) owns the key. Timeline shows a warning; pick a new key in the Recorder's <b>Keys</b> tab.
</details>

<details>
<summary><b>Can I add my webcam or overlays?</b></summary>
<br/>
Yes. Add a <b>Camera</b> source to a scene for a webcam, capture card or virtual camera, and <b>Browser</b>, <b>Text</b>, <b>Image</b>, <b>Media</b> or <b>Media playlist</b> sources for alerts, titles, pictures and music. Sources marked <b>Hidden from viewers</b> show only in your preview.
</details>

<details>
<summary><b>Can Timeline remove background noise from my mic?</b></summary>
<br/>
Yes. Choose <b>Filters…</b> in the Mic strip's menu in the audio mixer and turn on <b>Noise suppression</b> and the <b>Noise gate</b>. <b>Hear myself</b> lets you listen to the result.
</details>

<details>
<summary><b>Why does the benchmark ask for administrator rights?</b></summary>
<br/>
To read your game's exact frame times, Timeline uses Windows' own frame tracing (the same as PresentMon), which Windows only allows with administrator rights. It asks once when a benchmark starts; nothing else in Timeline ever needs them.
</details>

<details>
<summary><b>A video plays without sound or says it can't be played.</b></summary>
<br/>
Timeline plays most formats, Dolby Digital, DTS and ProRes included. For old films it asks whether to play now or make a copy. A few formats can't be played, like <b>Dolby TrueHD</b> sound: Timeline then says which one, so you know it isn't your file that's broken.
</details>

<details>
<summary><b>How much upload do I need to multistream?</b></summary>
<br/>
Each service gets the whole stream, so two services at 6,000 kbps need about 12 Mbps of upload. The Multistream tab shows the total; lower the bitrate on the Settings tab beside it if your upload is smaller.
</details>

<details>
<summary><b>An update broke something. Can I go back?</b></summary>
<br/>
Yes. Open Settings → <b>About</b> and press <b>Go back</b> beside the previous version. Your settings of that version come back with it, and you can return to the latest from the same place.
</details>

<details>
<summary><b>Do my friends need the video for watch together?</b></summary>
<br/>
No. The video streams from the host's PC; guests only need Timeline and the code.
</details>

---

## 💡 Why Timeline?

Most media players are slow, outdated, bloated or just hard to use. I felt the same, so I built Timeline, and now I'm sharing it with you. It focuses on speed, simplicity and a clean experience, and it is actively developed.

## 💬 Feedback

Found a bug or have an idea? [Open an issue](../../issues), or e-mail me at **sukritthakur821@gmail.com**.

<div align="center">
<sub>Made by <a href="https://github.com/LAAGU">LAAGU</a> · Powered by <a href="https://www.softwaretrinkets.com">softwaretrinkets</a></sub>
</div>
