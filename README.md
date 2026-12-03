# Rnote Desktop Workflow

This unofficial Windows build is based on [Rnote 0.14.2](https://github.com/flxzt/rnote/tree/v0.14.2). It adds Windows 11 Snap Layouts and two preferences for opening documents and using the mouse.

## Download and run

Download the Windows x64 ZIP from [Releases](https://github.com/Iceetia/rnote_i/releases). Extract the entire archive, then open `bin/rnote.exe`. Keep the `bin`, `lib`, and `share` folders together.

## What changed

- **Windows 11 Snap Layouts.** Drag the title bar to the top of the screen or to a screen edge to snap the window. Switching between edge layouts uses the Windows animation. Dragging the window out of a snap zone restores its previous size immediately. The Rnote title bar and menus keep their GTK appearance.
- **Reopen Last Saved Document.** Enable this in **Settings → General** to open the most recently saved Rnote document at startup. A file opened explicitly takes precedence. The switch is off by default.
- **Mouse Drawing.** Turn this off in **Settings → General** to pan the canvas with the primary mouse button while continuing to draw with a stylus. The switch is on by default.

Both switches use Rnote's translation system. Their titles and descriptions are available in English, Simplified Chinese, and Traditional Chinese.

## Build from source

See the [Windows build guide](misc/building/rnote-windows-build.md) for the MSYS2, Rust, and Meson setup.

The original project is [Rnote](https://github.com/flxzt/rnote). This fork is distributed under the [GNU GPL v3 or later](LICENSE).
