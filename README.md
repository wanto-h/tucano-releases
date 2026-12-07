# Tucano

Tucano is a Matrix client for Linux focused on voice, video and screen sharing, built from
[Cinny](https://github.com/cinnyapp/cinny) and [Element Call](https://github.com/element-hq/element-call).
It works with any Matrix account.

This repository only hosts the downloads.

## Install

1. Download `Tucano-<version>-x86_64.AppImage` from the [latest release](https://github.com/wanto-h/tucano-releases/releases/latest).
2. Make it executable: right-click it → Properties → Permissions → "Allow executing as a program"
   (or `chmod +x Tucano-*.AppImage`).
3. Double-click it. On first start Tucano offers to add itself to your applications menu.

Keep the file somewhere permanent (for example `~/Applications`). Tucano **updates itself**: it checks for
a new version at every start, downloads it in the background, and asks you to restart (or installs it
when you quit). **Help → Check for Updates…** checks right away (press Alt to show the menu bar).

### Requirements

- x86-64 Linux with a desktop session (Wayland or X11), and `fusermount` (present on almost every desktop).
- Calls need your homeserver to support Matrix calls with LiveKit (matrix.org does).
- Screen sharing on Wayland needs `xdg-desktop-portal` with a backend for your desktop (GNOME and KDE
  include one).
- Sharing other apps' audio with your screen needs PipeWire with `pipewire-pulse`, `pactl`, `pw-link`
  and `pw-dump`. On Debian/Ubuntu: `sudo apt install pipewire-pulse pulseaudio-utils pipewire-bin`.
- Screen sharing is lightest with a GPU that encodes H.264 through VA-API (AMD and Intel with Mesa).

## Problems?

In Tucano, press **Alt**, choose **Help → Save Diagnostic Report…**, and send the saved file. Access
tokens and passwords are masked in it, and message contents aren't logged.

## Source code

Tucano is free software under the [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), like Cinny
and Element Call. To get the source code of any release, open an issue in this repository.
