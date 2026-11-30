# Quillreel

Quillreel opens Bink video files (`.bik` and `.bk2`, the format many PC games
use for their cutscenes) on Linux and Windows. With it you can:

- **Play** them, with sound, seeking and a choice of audio track
- **Convert** them to everyday formats like MP4, MKV, WebM, MP3 or a folder of PNG images
- **Inspect** them to see resolution, length, frame rate and audio tracks

It comes with a simple app for everyday use and a command-line tool for scripts.

Quillreel is not affiliated with RAD Game Tools or Epic Games. See
[docs/LEGAL.md](docs/LEGAL.md).

## Download and install

Get the latest version from the
[Releases page](https://github.com/b1g-b8lls/Quillreel/releases).

- **Windows 10 or 11 (64-bit):** run the `…-windows-x86_64-setup.exe` installer.
  Quillreel appears in the Start menu, and you can open Bink files from Explorer.
- **Debian 13 / Ubuntu 26.04:** download the matching `.deb` and run
  `sudo apt install ./quillreel_*.deb`
- **Any other Linux:** download the `.AppImage`, make it executable
  (`chmod +x Quillreel-*.AppImage`) and double-click it.

The Windows and AppImage versions can update themselves (Help > Check for
Updates). The `.deb` packages update like any other package.

## Bink 2 (.bk2) videos need one extra file

Quillreel can't show the picture in Bink 2 videos on its own. Until you add
the decoder, `.bk2` files will only play and convert their **sound**.

The decoder is a file called `bink2w64.dll` that ships with games that use
Bink 2 (for example Fallout 4 or GTA V Enhanced). Look for it in the game's
install folder, then:

- **In the app:** Help > Bink 2 Video > Install DLL… and pick the file.
- **From the command line:** `quillreel bink2 install "/path/to/bink2w64.dll"`

That's it. Quillreel uses the file directly, on Linux too (no Wine needed).
Technical details are in [docs/bink2.md](docs/bink2.md).

## Command-line examples

```sh
quillreel play movie.bik
quillreel convert movie.bik movie.mp4
quillreel convert movie.bk2 audio.mp3     # sound only
quillreel convert --from 1:00 --to 1:30 movie.bk2 clip.mp4
quillreel inspect movie.bk2
```

Run `quillreel --help` to see every option. On Windows, `quillreel.exe` is in
`C:\Program Files\Quillreel`; with the AppImage, use
`./Quillreel-*.AppImage convert …`.

## For developers

**Build** (needs a C++23 compiler, make, pkg-config, SDL3 and FFmpeg's
development libraries; Qt 6 for the app, otherwise only the command-line tool
is built). On Arch: `pacman -S ffmpeg sdl3 qt6-base`.

```sh
make                 # builds build/quillreel and build/quillreel-gui
make test            # runs the tests (about two minutes)
sudo make install
```

Packaging (including the Windows build) is described in
[packaging/README.md](packaging/README.md), and how the program is meant to
behave is in [specs/](specs/).

## Thanks

[AudiFormer](https://github.com/AudiFormer) tested the Windows preview and
suggested many of the improvements in the app, and helped track down a sound
bug on Windows.

## License

GPL-3.0-or-later.
