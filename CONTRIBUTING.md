# Contributing to Quillreel

Please read [docs/LEGAL.md](docs/LEGAL.md) first: it has the repository rules.

## Building

You need g++ with C++23, make, pkg-config, SDL3 and the FFmpeg development
libraries (libavformat, libavcodec, libavfilter, libavutil, libswscale,
libswresample). The GUI also needs Qt 6 (Widgets, OpenGL Widgets, Network);
without it, `make` builds only the command-line tool.

On Arch: `pacman -S ffmpeg sdl3 qt6-base`.

```sh
make
./build/quillreel inspect movie.bk2
./build/quillreel inspect --json *.bk2
./build/quillreel convert movie.bik movie.mp4
./build/quillreel convert --no-video --all-audio movie.bk2 audio.mka
./build/quillreel convert movie.bik frames/%05d.png
./build/quillreel convert --quality small --height 720 movie.bk2 small.mp4
./build/quillreel convert --video-codec h265 --from 1:00 --to 1:30 movie.bk2 clip.mp4
./build/quillreel convert --lossless movie.bk2 archive.mkv   # exact copy: FFV1 + FLAC, all tracks
./build/quillreel play movie.bk2
./build/quillreel play --audio-track 2 --start 60 movie.bk2
./build/quillreel-gui ~/Videos/bink        # the GUI, with a folder of Bink files
sudo make install            # installs quillreel and quillreel-gui (PREFIX=/usr/local)
```

Run `quillreel --help` for every option and the player's keys.

## Packaging

`make package` builds every release package (.deb, AppImage and the Windows
installer) into `dist/`, inside podman containers. The Windows build is
cross-compiled from Linux with mingw-w64 against MSYS2's libraries; build it
alone with `make package-windows`. See
[packaging/README.md](packaging/README.md) for all the targets.

## Testing

```sh
make test                                   # CLI, convert and headless playback tests
QUILLREEL_SAMPLES=/videos/a:/videos/b make test  # also tests against real Bink files
QUILLREEL_BINK2_DLL=/path/to/bink2w64.dll QUILLREEL_SAMPLES=... make test  # plus Bink 2 video
```

The tests ignore any installed `bink2w64.dll`; pass one with
`QUILLREEL_BINK2_DLL`.

Playback tests run in real time with SDL's dummy drivers and Qt's offscreen
platform (no window, no sound) and take about two minutes.

## Bink 2 support

`quillreel bink2 install <dll>` enables Bink 2 video, `quillreel bink2 status`
says whether it's enabled, and `quillreel bink2 remove` disables it again. The
installed DLL is kept in `%LOCALAPPDATA%\Quillreel` on Windows. How Quillreel
loads RAD's DLL without Wine is described in [docs/bink2.md](docs/bink2.md).

## Where things are

- `src/`: `inspect.*`, `convert.*` and `player.*` (library code shared by the CLI and GUI), `play_sdl.*` (SDL3 player window), `output_format.*` (extension → encoders), `report.*` (inspect output), `main.cpp` (CLI)
- `src/bink2_dll.*`, `src/pe_image.*`, `src/win32_shim.*`: running a user-supplied `bink2w64.dll` (docs/bink2.md)
- `src/gui/`: the Qt GUI (`main_window`, `player_widget`, `video_view`, `qt_audio_sink`), see specs/gui.md
- `data/`: desktop entry and icon (SVG sources in `data/icons/src/`; `data/icons/render.sh` makes the PNG sizes)
- `specs/`: behavior specs (observed) and design specs
- `tests/`: test runner, ffprobe comparison, convert and playback tests
- `packaging/`: Linux and Windows package builds
- `docs/LEGAL.md`: legal notes and repository rules
