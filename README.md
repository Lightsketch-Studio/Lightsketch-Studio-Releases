# Lightsketch Studio

[![Downloads](https://img.shields.io/github/downloads/Lightsketch-Studio/Lightsketch-Studio-Releases/total?color=blue)](https://github.com/Lightsketch-Studio/Lightsketch-Studio-Releases/releases)

Lightsketch Studio is a 2D spectral light-transport renderer with a vector editor: place lasers,
lamps, lenses, prisms and mirrors and watch light paint rainbows, caustics and reflections. A
command-line tool and an MCP server let AI agents build and render scenes too.

- Website: [lightsketch.studio](https://lightsketch.studio)
- Web editor, nothing to install: [app.lightsketch.studio](https://app.lightsketch.studio)

## Download

Get the files from the [Releases page](../../releases); the newest release is at the top. While
Lightsketch Studio is in beta, every release is a pre-release.

| File                                       | What it is                                     |
| ------------------------------------------ | ---------------------------------------------- |
| `LightsketchStudio-<version>-setup.exe`    | Desktop app for Windows, installer             |
| `LightsketchStudio-<version>-portable.exe` | Desktop app for Windows, runs without install  |
| `lightsketch-x86_64-pc-windows-msvc.exe`   | Command-line tool, Windows                     |
| `lightsketch-x86_64-apple-darwin`          | Command-line tool, macOS on Intel              |
| `lightsketch-aarch64-apple-darwin`         | Command-line tool, macOS on Apple silicon      |
| `lightsketch-x86_64-unknown-linux-gnu`     | Command-line tool, Linux                       |
| `THIRD_PARTY_NOTICES.txt`                  | Notices for the software the tool includes     |

The Windows builds are not code-signed yet, so SmartScreen may warn on the first start: choose
**More info → Run anyway**. The desktop app tells you when a newer release is out.

## Command-line tool

`lightsketch` validates scene files (`.lsk`), renders them to images and videos, and runs an MCP
server. Each file above is the whole tool for one system.

1. Rename it to `lightsketch` (`lightsketch.exe` on Windows) and put it in a folder on your
   `PATH`, or tell your agent where it is.
2. On macOS and Linux, make it executable: `chmod +x lightsketch`. On macOS, also clear the
   download quarantine: `xattr -d com.apple.quarantine lightsketch`.
3. `lightsketch info` shows the version and the GPU it found.

```sh
lightsketch examples prism > prism.lsk
lightsketch render prism.lsk -o prism.png
```

`lightsketch --help` lists every command and flag. Video output and animated WebP need
[ffmpeg](https://ffmpeg.org) on `PATH`.

To work with an AI agent, choose **File → Connect an Agent** in the editor: it shows how to set up the
command-line tool or the MCP server, and the skill file that teaches the agent the scene format.

## Report a problem

In the app, **Help → Report a Problem…** opens a new issue here with the version, browser and GPU
filled in. You can also [open an issue](../../issues/new) directly; a screenshot or the `.lsk`
scene helps.
