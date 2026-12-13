# LRC Editor for PC

A Windows desktop version of the Android app [LRC Editor](https://github.com/Spikatrix/LRC-Editor) by Spikatrix. Create and edit `.lrc` lyric files: play a song, stamp each line as it's sung, fine-tune the times, and save.

The window has a **fixed size (about half your screen wide) and can't be resized**.

The whole app is **one file, `LRCEditor.exe`, about 1 MB**. Nothing has to sit next to it: the interface and its helper libraries are packed inside the exe. It is a small native Windows program that uses the Microsoft Edge engine already on your PC, so there are no models and no background work. On first start it unpacks about 1 MB into your user profile (`%LOCALAPPDATA%\LRCEditor`), which is also where it keeps your settings and the auto-saved session.

## How to use

1. Open **LRCEditor.exe** and click **New LRC file** (or **Open an .lrc file…** to edit an existing one).
2. Paste the lyrics, one line per row, and click **Continue**.
3. Click **Click here to select a song** and choose your audio file.
4. Press **Space** to play. At the start of each line, press **Enter** (or click **⏱ Stamp**). The next line is highlighted with a blue bar.
5. Fix mistakes: **+ / −** nudge a time (hold to move fast), **Re-stamp** replaces it, **▶** plays from that line.
6. Click **Done**, fill in the song details, and **Save…**.

Your work is auto-saved. If something closes unexpectedly, click **Restore last session** on the home screen.

### Shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| Enter | Stamp the next line without a time |
| ← / → | Back / forward 5 seconds |
| Ctrl+S | Finish and save |
| Ctrl+A | Select all lines |
| Esc | Clear selection |
| Double-click a line | Edit its text |
| Click / Shift-click | Select lines |

### Features (ported from the Android app)

- Stamp, re-stamp, nudge (+/−, hold to repeat) and manually enter timestamps
- Select several lines: edit, insert before/after, copy, paste, delete (times only, or lines too), **batch edit** (shift many times at once)
- Open existing `.lrc` files (including multi-timestamp lines, metadata tags and `[offset:]`)
- Song metadata (title, artist, album, composer, creator), optional three-digit milliseconds and leading-space output
- Playback speed (50–200%, with or without pitch change) for stamping fast lyrics
- Light, Dark and Darker themes
- Settings for the +/− step and a **reaction-time compensation** (subtracts a few milliseconds from stamps to make up for your key-press delay)

Tip: for the most accurate timing, use a constant-bitrate MP3 or WAV/FLAC. Some compressed formats seek imprecisely.

## Get the .exe (built free on GitHub)

Every file sits at the top level, so uploading is just drag and drop.

1. Create a new repository (any name, e.g. `lrc-editor-pc`).
2. On the repo page click **uploading an existing file** (or **Add file → Upload files**) and drag in these files, then **Commit changes**:
   `Program.cs`, `LRCEditor.csproj`, `app.manifest`, `index.html` (plus the optional `README.md` and `.gitignore`).
3. Create the build file by hand, because hidden folders don't upload by dragging. Click **Add file → Create new file**, type the name `.github/workflows/build-exe.yml` (the slashes create the folders), paste in the contents of `build-exe.yml`, and **Commit changes**.
4. Open the **Actions** tab → **Build Windows app** → **Run workflow**.
5. After about a minute, open the finished run and download **LRCEditor** under *Artifacts*. GitHub delivers it as a zip containing just **LRCEditor.exe**. Unzip it, put the exe anywhere, and run it.

The build fetches Microsoft's WebView2 helper libraries itself and packs them inside the exe. It prints the exe's size in its log and fails if it ever goes over 10 MB. If a source file is missing from your repo, the first step tells you exactly which one.

*Prefer to download the exe directly instead of a zip?* Create a release with a tag such as `v1.0` (repo page → **Releases** → **Create a new release**). The workflow runs and attaches `LRCEditor.exe` to that release.

**Requirements:** Windows 10 or 11 with .NET Framework 4.8 (built into current Windows) and the Microsoft Edge WebView2 Runtime (built into Windows 11 and most updated Windows 10 PCs; if it's missing, the app offers to open the download page).

Windows may warn about an "unknown publisher" because the app isn't code-signed: click **More info → Run anyway**.

## Changing the window size

At the top of `Program.cs`:

```csharp
const double WidthFraction = 0.50;   // 50% of the screen width
const double HeightFraction = 0.85;  // 85% of the screen height
const int MinW = 780, MinH = 600;    // never smaller than this
```

The window is never smaller than `MinW × MinH` (scaled for your display zoom), because the interface needs that much room.

## License and credit

This app is a port of LRC Editor by [Spikatrix](https://github.com/Spikatrix), which is licensed under the **GNU GPL v3**. Because it is derived from that work, this project must also be GPL-3.0. On GitHub, use **Add file → Create new file**, name it `LICENSE`, then click **Choose a license template** and pick *GNU General Public License v3.0*.
