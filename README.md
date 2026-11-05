# AOSP Cursors for Linux & Windows

![Banner](banner.png)

This is a cursor theme for Linux and Windows, converted from the cursor vector
assets found in the Android Open Source Project source code. It is customizable and scalable.

## Installation

### Linux
On KDE, go to System Settings > Colors & Themes > Cursors > Get New...
and search for "AOSP Cursors" then click Install. It should be available
in the Cursors page now, select it and press Apply.

On other environments, you can download the latest `-linux.tar.xz` file from
[Releases](../../releases) or from [OpenDesktop](https://www.opendesktop.org/p/2361737)
and extract it into `~/.icons/` or `~/.local/share/icons/`, then follow your environment's
documentation on how to apply cursor themes.

### Windows
Download the latest `-windows.zip` file from [Releases](../../releases), extract it, then
right click `install.inf` and select "Install".

## Building

You need the following dependencies to run the conversion and build script:
- `bun` for the JavaScript runtime
- `kcursorgen` (part of the `breeze` package) for SVG to XCursor conversion
- `xcursorgen` (from `xorg-xcursorgen`), required by `kcursorgen`
- GNU `tar` for Linux packaging
- optionally `win2xcur` (from pip) for building a windows theme
- optionally `zip` for Windows packaging

After cloning the repo, install the npm dependencies:
```bash
bun install
```

To build for Linux:
```bash
bun run build_theme.js
```

To build for Windows:
```bash
BUILD_WINDOWS=true bun run build_theme.js
```

It should be ready as an archive file in the `output` directory.

> [!NOTE]
> Please note that building a Windows theme directly on Windows still requires
> getting xcursorgen to work, you may want to try WSL or another Linux
> environment of some sort.

## Customization

You can further customize the theme by editing `color_map.json` to change
stroke/fill colors, and the constant declarations at the top of `build_theme.js`
for controlling available sizes and shadow parameters. Make sure to rebuild after
making your desired changes.

The script should also work with cursor drawables from other ROMs given that they
follow the same format, please open an issue if that doesn't work.

## Licenses & Attribution

Android assets included in this repo and theme output are property of their
respective owners and are distributed under the Apache 2.0 license, with
modifications including converting to other formats and embedding drop shadows.
The full license text can be found in the `NOTICE` file.

Other code in this project is property of @Tech-Tac and is licensed under
the GPLv3, the full license text can be found in the `LICENSE` file.
