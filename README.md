# SlopCut

A fast, lightweight multi-track video editor for Windows, built on Electron and plain JavaScript (no framework, no bundler), with FFmpeg doing the decoding and encoding.
(This is vibecoded and not an actual project)

## Run

```powershell
npm install
npm start
```

`ffmpeg` and `ffprobe` must be on your `PATH`; otherwise SlopCut asks where `ffmpeg.exe` is on first launch. If Electron fails to start with a missing-binary error, run `node node_modules/electron/install.js`.

## Build

```powershell
npm run dist
```

Copies `ffmpeg.exe` and `ffprobe.exe` from your `PATH` (or from `FFMPEG_DIR`) into `vendor/ffmpeg` and builds `dist/SlopCut-Setup-x.y.z.exe` (installer) and `dist/SlopCut-x.y.z-portable.exe`. SlopCut looks for ffmpeg in a path set in the app, then the bundled copy, then `PATH`. The bundled ffmpeg is GPL-licensed; keep its license file next to it in `resources/ffmpeg` if you share the exe.

## Develop

```powershell
npm test              # all tests
npm test -- export    # only tests whose name contains "export"
npm run typecheck     # TypeScript's checker over the JavaScript (should report nothing)
npm run release       # or scripts\release.bat
```

- **Tests** start SlopCut in test mode with a temporary settings folder (your real settings are never touched), make their own test media with ffmpeg, run `tests/suite.js` inside the app and exit with an error code if anything failed.
- **Release** checks that everything is committed and the version in `package.json` is new, runs the tests and type check, builds, then (after asking) pushes and creates the GitHub release with the installer and portable exe. It needs the GitHub CLI (`gh auth login`); `npm run release -- --dry-run` shows what would happen.
- **Updates**: SlopCut checks the latest release on [`Slaysky/Slopcut-Releases`](https://github.com/Slaysky/Slopcut-Releases/releases) on start (Settings can turn that off). An installed copy can download and run the new installer (**Update now**); the portable exe gets a link to the release page. This needs the repository to be public, with releases tagged `vX.Y.Z` and the setup exe attached.

## Features

### Timeline and editing
- **Tracks**: any number of video and audio tracks; the top video track draws on top. Hide, mute, lock, isolate (preview only that track) and rename tracks; a **magnet** keeps a track's clips packed left. Settings → **Default track** picks the track a new project starts with.
- **Editing**: move, trim, split, split left/right, duplicate, group, ripple delete (`Shift+Delete`), copy/cut/paste at the playhead, ripple trim (`R`), slip (`Y`) and slide (`U`), trim to playhead (`Shift+Q` / `Shift+W`), and undo with a named **History ▾**.
- **Close gaps**: on one track (right-click it; clips grouped with them follow), or everywhere nothing is on any track (right-click empty space / More ▾), so sound stays in sync. **Nudge** selected clips a frame with `Alt+←/→` (`Alt+Shift` for 10).
- **Track heights**: drag a track header's bottom edge to make that track taller or shorter (double-click resets it); right-click → Track height for Compact / Normal / Tall on every track.
- **Restore clips to full** (`Ctrl+J`): puts pieces of one clip back together, including a part split out between them.
- **Compound clips** (right-click several clips → Combine): turn them into one clip that moves, trims and takes effects as a unit, at once (nothing is rendered) and with every audio track kept; **Open compound clip** puts the clips back to edit.
- **Drag in** media, text, shapes and effects: onto a track (flush against a clip if it would overlap), or between tracks for a new one.
- **Markers** (`M`, `[` / `]` to jump): name, colour, **notes** and drag them; clips snap to them. **Marker list** (`Ctrl+Shift+M`) shows them all with names and notes to edit.
- **Beat markers**: finds a music clip's tempo and puts small markers on every beat (or every 2nd, 4th, 8th), so cuts snap onto the beat. **Cut to the beat** lays the selected clips one after another on the beat markers, 1, 2, 4 or 8 beats each.
- **Colour labels** (right-click a clip or media item → Colour label): colour clips and media to sort them at a glance; clips added from labelled media take its label. The media list has a **sort** menu (import order, newest, name, colour label, type, length, used in the timeline).
- **Paste look… (choose what)** (`Ctrl+Alt+Shift+V`): paste only some of a copied look - position and size, crop, colour, filters, mask, blend, chroma key, motion effect, text style or voice effect.
- **Overlap marks**: clips overlapping on a track that isn't magnetic get a red mark, and a drag that ends a little over the next clip moves it to touch instead.
- **Speed** (0.1×–16×), **speed ramps**, **reverse** and **freeze frame** (`Shift+F`).
- **Selection**: Ctrl/Shift+click, drag a box, Alt+click one clip of a group; click empty space or `Esc` to deselect.
- **Timeline zoom**: a slider up to 1000% (100% = the whole project fits) with the percentage next to it - type a bigger one if you need it; the toolbar above the timeline uses icons (hover one for its name).
- The view follows the playhead, also when you drag it past an edge or an edit moves it out of sight.

### Picture
- **Transforms** with on-canvas handles, **crop**, **masks** (rectangle, rounded, circle, ellipse, diamond, star, heart, linear split, band; angle, feather, invert; one-click facecam circle), **blend modes** (screen, multiply, overlay, soft/hard light, dodge, burn, difference, exclusion, hue, colour, luminosity…).
- **Transitions tab** (common ones first, with a search box): crossfade, dips, slide, slide up, wipe, wipe up, zoom, whip pan, flash, barn doors, clock wipe, blinds, shape wipes (circle, diamond, star, heart), **Cube spin** (the two clips are faces of a turning cube), flip, blur, spin, glitch and pixelate. Hover one to see it play. **Reverse** runs one the other way (other side, zoom out, shape closing, cube turning the other way), in the tab or the inspector. Click one to put it on the selected clips (or the cut at the playhead), or drag it onto a cut; type any length - up to what the two clips allow. Right-click one to put it on every cut of the track; the inspector sets its **easing** and can copy it to all cuts of the track.
- **Keyframes** for every number, with easing and a **keyframe graph**; **zoom / pan** (slow zoom in or out, pans, Ken Burns, punch in) makes the keyframes for you, with an amount; a **Zoom** slider sizes both ways at once.
- **Colour**: filters, exposure/temperature/tint/curve, **LUTs** (`.cube`), sharpen and stabilize. **Match colour** (inspector → Look) makes a clip's colours match another clip's, saved as a LUT on the clip.
- **Animated GIFs and WebPs** import as looping, see-through video clips (the animation repeats to 30 s; trim it to the length you want).
- **Chroma key**: **Simple** removes one colour everywhere. **Advanced** removes several colours, each everywhere or only where it touches points you place (a magic wand), with spill removal and a **Show cut-out** view.
- **Text** with outlines, shadows, boxes, custom fonts, in/out animations and presets (27 built in, e.g. captions, news banner, name card, quote, code, subscribe; your own saved ones under a separate My presets tab; searchable); **shapes and stickers** (arrows, boxes, highlighter, speech and thought bubbles, burst, tick, cross, stars, hearts, a corner frame and more, plus about 90 emoji); **attached effects** (drop an effect onto a clip, or click one with clips selected: it applies to that clip only and moves, trims and splits with it, shown as a bar on top of the clip like attached audio below it; detach it to an effect clip, or drag an effect clip onto a clip (or right-click → attach to the clip below) to attach it; while an effect is dragged over a clip the preview shows the clip with it; with the clip's Effects tab open, effects set to a rectangle or ellipse are moved, sized and turned on the preview - click a box or its section to pick which, click again where boxes overlap for the next); **effect clips** (adjustment layers, e.g. a moving blur, or looks like Cinematic, Vintage, VHS, Noir, Night vision, film grain, vignette, RGB split, glow and scan lines). The Text, Shapes, Effects, Transitions and Sounds tabs show **favourites** (☆ on a tile) and, if Settings → Editing turns it on, **recently used** first, then the common ones, and have a search box. Text animations include zoom, shrink, drop and bounce, spin, blur, glitch, and letter-by-letter / word-by-word ones. **Effects and transitions can be saved as your own presets** (★ Save as preset in the inspector) under My presets; pointing at an effect shows it on the preview. An **audio visualizer** shape (bars, mirrored bars, waveform or circle) moves with the sound.
- **Motion effects** (Transform → Motion effect): camera shake, wiggle, float, sway, pulse, pulse on beats and spin, with strength and speed, on top of a clip's own movement.
- **Motion tracking**: a title or sticker follows something in the video.
- **Blurred background** (Transform → Background, or **Make vertical 9:16 ▾ → Whole picture, blurred background**): a soft, darker copy of the clip fills the rest of the frame behind it.
- **Position X / Y** are measured from the middle of the frame (0, 0 = centred); Settings → Editing switches back to pixels from the top-left corner.
- **Canvas presets** (16:9, 9:16, 1:1, 4:5, 4:3, 21:9) re-fit what is on the frame: footage that filled it still fills it, the rest keeps its place.
- **Auto-reframe**: after **Make vertical 9:16**, click the subject and the clip follows it.
- **Layout templates**: save a project's look and apply it to another.

### Sound
- A video's audio tracks stay attached to it; **Detach audio** (`Ctrl+Shift+D`) moves them to audio tracks.
- **Mixer** (`Ctrl+Alt+M`): a fader, meter, mute and solo per track, and one per audio track of the videos on a track (game and mic in an OBS recording each get their own); used by the export too.
- **Volume lines** (drag; click to add points) that move together for several selected clips; fades; per-track volume keyframes.
- **Voice ducking** (🎙 Voice), **reduce noise**, **voice effects**, an **equalizer** (bass / mid / treble with presets) and **match loudness**.
- **Text to speech** (`Ctrl+Shift+T`, or the Sounds tab): a Windows voice reads your text onto an audio track at the playhead, offline; optionally with the text as a caption. Listen first (with a seek bar); edit it later (right-click → Audio → Edit text to speech, or the inspector) and every clip using it, and its caption, update.
- **Sounds tab**: **Sounds** that come with SlopCut (27 ship with the app, all CC0 - ding, boing, pluck, rimshot, wrong buzzer, crickets, riser, glitch, swooshes, camera shutter, censor beep, notifications, typing, UI clicks and more; credits in `assets/sounds/README.txt`, which also says which sounds may be added) and **My sounds** (+ Add sounds…, drop audio files on the list, or put them in `%APPDATA%/SlopCut/Sounds`); listen, click or drag in. **🔊 Sound** in the Transitions tab adds a whoosh, swoosh, glitch or camera shutter sound to new transitions' cuts, picked by file name.
- **Record voiceover** (`Ctrl+Shift+R`, or the Sounds tab): pick a microphone, watch the level, 3-2-1, and it records onto an audio track from the playhead while the timeline plays (muted, so the speakers aren't recorded).
- **Cut silences**, **find highlights** (markers on loud moments), **sync by audio** and **split at scene changes**.

### Speech
- **Subtitles**: import `.srt` / `.vtt`, or **auto subtitles** with whisper.cpp (you download whisper-cli.exe and a model).
- **Edit by transcript**: read what's said, click a word to go there, select words and press `Delete` to cut them out; **Select ums and uhs**; search one transcript or all of them.
- **Find and replace** (`Ctrl+H`) in every text clip, captions and subtitles included (match case, whole words; word-by-word captions keep their timing).
- **Word-by-word captions**: short captions that highlight each word as it's spoken. **Caption styles** (inspector → Text → Caption style) restyle all of them at once: Classic, Bold pop, Word box (a coloured box behind the spoken word), Boxed line, Words appear, Minimal (unspoken words faint) and One word (a single big word at a time). New captions use the style picked last; lines too wide for the frame shrink to fit.

### Playback
- `Space`, `J` / `K` / `L` shuttle, frame steps (`←` / `→` or `,` / `.`; `Shift+,` / `Shift+.` for 10 frames), **loop playback** (`Ctrl+L`: the selected clips, between markers, or everything).
- Click the time or volume in the playback bar to type a value (`1:23`, `83.5`, `+2`…).
- **Render for smooth playback** (More ▾) for heavy stretches; preview quality, level meter, full screen (`F`), **Save frame** (`Ctrl+Shift+P`).
- **Before / after** (`Ctrl+Alt+B`): a split line over the preview - left of it without colour, filters, LUT and effects. Drag it; double-click it to close.
- **Scopes** (`Ctrl+Alt+W`): waveform, RGB histogram and vectorscope of the preview picture, and a **spectrogram** of the sound (the 16 s up to the playhead: live while playing, read from the files while paused). Click one to open it large: scroll to zoom, drag to move, double-click to reset, Esc to close.
- Before / after, the scopes and Save frame are under the **preview tools** button in the playback bar.

### Export
- **Video** (x264, x265, AV1, VP9 and NVIDIA/AMD/Intel encoders; MP4, MKV, MOV, WebM), **GIF** or **audio only**.
- **Range**: the whole project, the selected clips, the loop range, between two markers, or typed times.
- **Smooth slow motion** (inspector → Speed, below 1×): blend frames, or follow the motion (motion-compensated, slower to export). Export only; the preview repeats frames.
- Settings the preview doesn't show live (smooth slow motion, stabilize) put an **EXPORT** tag on the clip, and a note on the preview while the playhead is on it, with **Render to see it**: renders up to 10 s there with the export's settings, so the preview shows exactly what the export will. Sharpen shows in the preview (a close look-alike of the export's).
- **Size limits** (8 MB to 1 GB or custom), **normalize loudness**, **markers as chapters** (and a **YouTube chapters** list), presets and **export sets**.
- A **queue** runs exports in the background. Simple timelines use a fast direct ffmpeg export; the export window says which path it uses.
- Exports are written under a temporary name, so a failed one never replaces an existing file.

### Projects and media
- Projects are `.slopcut` files. Unsaved work is kept when you quit or crash and comes back on the next start; undo still works after reopening.
- Each save keeps the previous version (**More ▾ → Open an earlier save**). **Collect project** copies a project and its files into one folder.
- **Media list**: a list or **grid** view, a **filter** (all, video, audio or images) and a sort menu next to the search box; skim a thumbnail to scrub through it; while skimming press **I** / **O** to mark the part to use (**X** clears) - clips added from it use only that part. Folders, search, **remove unused media**, **clean up dropped media** (Project settings → Storage: files dragged in from web pages that no project uses go to the Recycle Bin; **Clear everything** also clears the preview cache), **relink missing media**, and a **watch folder** for new recordings.
- **Opening from Explorer**: the installer registers `.slopcut` files; for the portable copy, use **Settings → Project files → Use this SlopCut**.

### Settings
- Sections: **General**, **Editing**, **Export**, **Performance** and **Files & backup**, with on/off switches. Interface size (90–150%; toolbars fold extra controls into a **⋯** menu when they run out of room), GPU use, audio scrubbing, notifications, preview cache limit, rebindable **shortcuts**, and backing up / restoring your settings.
- Errors are written to a log (Settings → **Open error log**).
- **CapCut mode**: give it a try <3

## How it works

- `src/js/compositor.js` draws each frame on a 2D canvas; **the preview and the export share it**, so the export looks like the preview. Chroma keys and LUTs run on the graphics card (WebGL) when they can.
- **Preview**: `<video>` and `<audio>` elements follow the playhead, using 720p preview copies (cached in `%APPDATA%/SlopCut/cache`) for fast scrubbing. A copy is only made when the file needs one (files with a keyframe at least every second, up to 1080p, are used as they are); it is made on the graphics card when that is faster (AMD, NVIDIA and Intel; bigger, ordinary 8-bit video), else on the CPU, and the way that worked is remembered.
- **Export**: frames are decoded from the original files by FFmpeg (as YUV, turned into colours by the graphics card while drawing), drawn, and piped into an FFmpeg encoder; sound is mixed entirely inside FFmpeg from the original streams.
- `src/js/app.js` starts the app; `exportDialog.js`, `project.js`, `menus.js` and the other modules in `src/js` hold one area each.
