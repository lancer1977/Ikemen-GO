
<p align="center">
  <a href="https://ikemen-engine.github.io/">
    <img src="https://github.com/user-attachments/assets/0dcd7ae1-5c9d-44e1-aa32-9ec4b9ed3952" style="width: 699px; alt="IKEMEN GO Logo"/>
  </a>
</p>

Ikemen GO is an open source fighting game engine that supports resources from the [M.U.G.E.N](https://en.wikipedia.org/wiki/Mugen_(game_engine)) engine, written in Google’s programming language, [Go](https://go.dev/). It is a complete rewrite of a prior engine known simply as Ikemen.

## Tags

- ikemen
- ikemen-go
- game-dev
- streaming
- dotnet
- docker

## Related Repos

- `Ikemen.Desktop`
- [`_ikemen`](../_ikemen/)
- [`channel-cheevos`](../channel-cheevos/)

## ChannelCheevos Ownership Note

- Canonical streamer/debug and remote-launch docs live in [`./docs/features/ikemen-go/README.md`](./docs/features/ikemen-go/README.md).
- The matching phased roadmap lives in [`./docs/roadmaps/ikemen-go-launch-customization/README.md`](./docs/roadmaps/ikemen-go-launch-customization/README.md).
- This repo stays the engine/runtime reference while product ownership lives in Channel Cheevos.

## Documentation

- [Docs Index](./docs/README.md)
- [Feature Index](./docs/features/README.md)
- [Roadmap Index](./docs/roadmaps/README.md)

## Features
Ikemen GO aims for backwards-compatibility on par with M.U.G.E.N version 1.1 Beta, while simultaneously expanding on its features in a variety of ways.

Refer to [our wiki](https://github.com/ikemen-engine/Ikemen-GO/wiki) to see a comprehensive list of new features that have been added in Ikemen GO.

## Installing
Ready to use builds for Windows, macOS and Linux can be found in the [releases section](https://github.com/ikemen-engine/Ikemen-GO/releases) of this repository. You can find nightly builds [here](https://github.com/ikemen-engine/Ikemen-GO/releases/tag/nightly) as well, which update on every commit.

## Running
Download the ZIP archive that matches your operating system and extract its contents to your preferred location.

On Windows, double-click `Ikemen_GO.exe`.
On macOS or Linux, double-click `Ikemen_GO.command`.

## Developing
These instructions are for those interested in developing the Ikemen GO engine itself. Instructions for creating custom stages, fonts, characters and other resources can be found in the community forum.

### Source prerequisites

To build from source, install the toolchain listed in
[`BUILDING.md`](./BUILDING.md): Go 1.20 or newer, `git`, `make`,
`pkg-config`, `nasm`, `yasm`, and `SDL2`. `libxmp` is optional unless you
want native module playback, in which case build with `-tags libxmp`.
Use the Windows/MSYS2 or Linux sections in that file for the exact
per-OS install commands.

On apt-based Linux systems, [`scripts/install-linux-build-deps.sh`](./scripts/install-linux-build-deps.sh)
installs the Linux build package set plus the optional FFmpeg development
packages, `xvfb` for headless smoke/display probes, and the extra `libgl` /
`gtk` packages used by its pkg-config checks.
The current engine code uses Go's experimental `arena` package, so Linux
builds and tests must run with `GOEXPERIMENT=arenas` set in the environment.

`build/build.sh` auto-builds a minimal FFmpeg by default, so system FFmpeg
development packages are optional unless you want to use them. Android APK
builds also require Docker.

### Building
For setup and platform-specific steps, see [BUILDING.md](./BUILDING.md).
It covers Windows, Linux (including ARM64), macOS (Apple Silicon and Intel), and Android (APK via Docker).

### Debugging
In order to run the compiled Ikemen GO executable, you will need to download the [engine dependencies](https://github.com/ikemen-engine/Ikemen-GO-Screenpack) and unpack them into the Ikemen-GO source directory. After that, you can use [Goland](https://www.jetbrains.com/go/) or [Visual Studio Code](https://code.visualstudio.com/) to debug.

## Troubleshooting
If you run into any issues with Ikemen Go, you can report it on our [issue tracker](https://github.com/ikemen-engine/Ikemen-GO/issues). It is recommend to read [this page](https://github.com/ikemen-engine/Ikemen-GO/blob/develop/CONTRIBUTING.md) before submitting a bug report.

## References
- [The original reposity of Ikemen GO.](https://osdn.net/users/supersuehiro/pf/ikemen_go/) This project was forked from this repository due to its original author seemingly abandoning the project.

- [The default motif bundled with the engine.](https://github.com/ikemen-engine/Ikemen-GO-Screenpack) Note that this motif is licensed under CC-BY 3 rather than Ikemen GO's source, which is MIT.

## Name
"Ikemen" is an acronym of:

**い**つまでも **完**成しない **永**遠に **未**完成 **エン**ジン  
**I**tsu made mo **K**ansei shinai **E**ien ni **M**ikansei **EN**gine

## License
Ikemen GO engine is under the MIT License.
Bundled screenpack assets are under Creative Commons licenses.
See the bundled license files for more details.
This program statically links FFmpeg (LGPL v2.1).

The exact corresponding source for the FFmpeg build is provided on the [release page](https://github.com/ikemen-engine/Ikemen-GO/releases/latest) as Source-code-FFmpeg.tar.gz. You may rebuild this application against a modified FFmpeg.

## Issues

Issues for this repository are tracked in Jira, in the [RETRO project](https://polyhydra.atlassian.net/browse/RETRO), under the label `gh-ikemen-go`. GitHub Issues here are no longer used for new work, and the open ones were moved to Jira on 2026-12-11.
