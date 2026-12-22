<div align="center">

# Magic Home Controller

🌐 **Available in:** 🇬🇧 **English** | [🇷🇺 Русский](README_RU.md)

</div>

<p align="center">
  <img width="128" height="128" alt="Magic Home Controller icon" src="icon.ico" />
</p>

---

## Features

- Native Qt 6 desktop app for Windows and Linux (Windows installer/portable build, Linux tarball)
- Wi-Fi device discovery (UDP) and control over TCP (Magic Home protocol, port 5577) with automatic reconnection
- HSV color wheel, brightness, smooth transitions, and editable palettes of two to four colors
- Ambilight screen capture with monitor, region, and capture-backend selection (WGC, DXGI, GDI with automatic switching)
- 11 effects and 13 capture regions including grids and a custom rectangle
- **Two capture editors:**
  - **Simple** — ready-made regions and global sliders
  - **Advanced** — your own layers, drawn with rectangle, move and hand tools
- **Per-layer adjustments:** share (weight), brightness, saturation, smoothing, and RGB/R/G/B curves with a histogram
- Layer cut-outs (subtract areas) with their own masks
- Undo/redo history of the layer stack
- The resulting colour is shown live: the colour of the selected layer on the left, the combined colour on the right
- System tray, quick-settings popup, and diagnostic log window
- Crash log with a symbolised call stack (`crash.log`)
- Persistent settings, two languages, and optional Windows startup

### Ambilight layers

The Advanced tab lets you build the capture area out of layers. Each layer has its own areas,
optional cut-outs, and adjustments. Two colours are shown at the bottom of the panel:

- **left** — the colour of the selected layer on its own;
- **right** — the colour the strip will actually receive, with all enabled layers mixed by their share.

Curves are applied per channel after brightness and saturation, and before the layers are mixed,
the same way Photoshop applies its adjustment layers. Curve points are stored with the layer,
so they survive a restart.

---

### Effects

| Effect | Description |
| :- | :- |
| **Static** | Solid color — Color 1 of the palette |
| **Breath** | Smooth fade-out and fade-in of Color 1 |
| **Rainbow (HSV)** | Full HSV cycle (the palette is not used) |
| **Gradient** | Smooth transition between Color 1 and Color 2 of the palette |
| **Strobe** | Rapid flashes of Color 1 (on/off) |
| **Pulse** | Decaying pulse of Color 1 |
| **Wave** | Wave across the whole palette (ease-in-out) |
| **Fire** | Random flashes of palette colors, imitating fire |
| **Random flashes** | Random palette color, changing about 4 times per second |
| **Chase** | Fast circular cycling of palette colors |
| **Color cycle** | Smooth cyclic transition through all palette colors |

---

## Screenshots

<table align="center">
  <tr>
    <td valign="top"><img src="screenshots/en/main_en.png" width="280" alt="Main screen"></td>
    <td valign="top"><img src="screenshots/en/effects_en.png" width="280" alt="Effects"></td>
    <td valign="top"><img src="screenshots/en/settings_en.png" width="280" alt="Settings"></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td valign="top"><img src="screenshots/en/ambi_main_en.png" width="280" alt="Ambilight"></td>
    <td valign="top"><img src="screenshots/en/ambi_edit_easy_en.png" width="580" alt="Ambilight editor, simple mode"></td>
  </tr>
  <tr>
    <td valign="top"></td>
    <td valign="top"><img src="screenshots/en/ambi_edit_advanced_en.png" width="580" alt="Ambilight editor, advanced mode"></td>
  </tr>
</table>

<p align="center">
  <img src="screenshots/en/tray_rgb_en.png" height="280" alt="Tray">
  <img src="screenshots/en/tray_en.png" height="280" alt="Tray color picker">
</p>

---

## Installation

### Windows

1. Open the [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) page.
2. [**Download the latest version**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) — the `Magic-Home-Controller-Setup-<version>-x64.exe` installer.
3. Run the installer and accept the Windows UAC prompt.
4. Launch **Magic Home Controller** from the Start menu or the desktop shortcut.

The installer (~38 MB) includes the Qt libraries and MSVC Runtime, so nothing needs to be installed separately. The default directory is `C:\Program Files\Magic Home Controller`.

### Linux

1. Download `Magic-Home-Controller-<version>-linux-x64.tar.gz` from the [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) page.
2. Extract it to any directory:
   ```bash
   mkdir magic-home-controller && tar -xzf Magic-Home-Controller-<version>-linux-x64.tar.gz -C magic-home-controller
   ```
3. Install the runtime libraries with your distribution's package manager. The bundle already contains Qt, but it relies on the system X11/XCB, OpenGL, fontconfig, and D-Bus libraries. The Linux build needs glibc 2.39 or newer (Ubuntu 24.04+, Debian 13+, Fedora 40+, Arch Linux, openSUSE Tumbleweed).

   Debian / Ubuntu:
   ```bash
   sudo apt-get install -y libgl1 libegl1 libxkbcommon0 libxkbcommon-x11-0 libfontconfig1 libdbus-1-3 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-shape0 libxcb-xfixes0 libxcb-xinerama0 libxcb-xkb1 libxcb-randr0 libxcb-render0 libxcb-shm0 libxcb-sync1
   ```

   Fedora:
   ```bash
   sudo dnf install -y mesa-libGL mesa-libEGL libxkbcommon libxkbcommon-x11 fontconfig dbus-libs xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb
   ```

   Arch Linux:
   ```bash
   sudo pacman -S --needed mesa libxkbcommon libxkbcommon-x11 fontconfig dbus xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb
   ```

   openSUSE:
   ```bash
   sudo zypper install -y libGL1 libEGL1 libxkbcommon0 libxkbcommon-x11-0 libfontconfig1 libdbus-1-3 libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 libxcb-render-util0 libxcb-shape0 libxcb-xfixes0 libxcb-xinerama0 libxcb-xkb1 libxcb-randr0 libxcb-render0 libxcb-shm0 libxcb-sync1
   ```
4. Run `./Magic-Home-Controller`.

Package names can differ slightly between distribution releases. A system tray requires a StatusNotifier/AppIndicator host (for example `gnome-shell-extension-appindicator` on GNOME, or `libappindicator` support in KDE/XFCE).

#### Arch Linux package

Arch users can install the native package from the [**Releases**](https://github.com/HelloGames-ds/magic-home-controller/releases/latest) page instead of the tarball:

```bash
sudo pacman -U magic-home-controller-<version>-1-x86_64.pkg.tar.zst
```

The package uses the system Qt 6 from the Arch repositories and installs `/usr/bin/magic-home-controller`, a `.desktop` entry, and the application icon. To build it from the PKGBUILD in this repository:

```bash
cd packaging/arch && makepkg -si
```

When preparing a new version, update `pkgver`, refresh `sha256sums` with `updpkgsums`, and regenerate `.SRCINFO` with `makepkg --printsrcinfo > .SRCINFO`.

Linux limitations:

- Ambilight backends DXGI, WGC, and GDI are Windows-only. On Linux Ambilight uses Qt screen capture (`QScreen::grabWindow`): it works on X11/XWayland; on pure Wayland the compositor may deny screen capture.
- Windows startup (registry `Run` key) is not available; add the binary to your desktop environment's autostart instead.
- The Windows installer, `crash.log` minidumps, and `%APPDATA%` paths do not apply; settings and logs live in `~/.local/share/Magic Home Controller` (or `$XDG_DATA_HOME/Magic Home Controller`).

---

## First connection

Make sure the controller and your computer are on the same network.

You can enter the controller IP manually on the **Settings** tab, or find it automatically:

1. Open the **Settings** tab.
2. Click **Find Magic Home devices**.
3. Select the controller from the list and click **Use selected** (the IP will be filled in).

The application automatically reconnects after a temporary connection loss and restores the last color/pattern.

---

## Building from source

### Windows

Required tools for Windows (MSVC x64, C++17):

- [Visual Studio](https://visualstudio.microsoft.com/) — workload «Desktop development with C++»
- [CMake](https://cmake.org/download/)
- [Ninja](https://ninja-build.org/)
- [Qt 6.8](https://www.qt.io/download-qt-installer) — Widgets and Network modules
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) — only for building the installer
- C++/WinRT headers (in the `vendor/winrt` directory)

Build the portable Release package:

```bat
build-release.cmd
```

The result is written to `dist-cpp\`.

Build the Windows installer:

```bat
build-installer.cmd 1.2.4
```

The installer is written to `installer-output\Magic-Home-Controller-Setup-<version>-x64.exe`.

### Linux

Required tools (C++17):

- CMake 3.21+ and Ninja
- A C++17 compiler (GCC 11+ or Clang 14+)
- Qt 6.8 or newer with the Widgets and Network modules (official Qt Online Installer, `aqtinstall`, or a distribution whose Qt is 6.8+)
- XCB/OpenGL development headers

Install the build dependencies with your distribution's package manager. The commands below also install the distribution's Qt 6 development package; if it is older than 6.8, install Qt 6.8+ separately (for example `pip install aqtinstall && aqt install-qt linux desktop 6.8.3 linux_gcc_64 -m qtbase`) and point CMake at it with `-DCMAKE_PREFIX_PATH`.

Debian / Ubuntu:
```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake ninja-build qt6-base-dev libgl1-mesa-dev libxkbcommon-dev libxkbcommon-x11-dev libxcb-cursor-dev libxcb-icccm4-dev libxcb-image0-dev libxcb-keysyms1-dev libxcb-render-util0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxcb-xinerama0-dev libxcb-xkb-dev libxcb-randr0-dev libxcb-render0-dev libxcb-shm0-dev libxcb-sync1-dev libfontconfig1-dev libdbus-1-dev
```

Fedora:
```bash
sudo dnf install -y gcc-c++ cmake ninja-build qt6-qtbase-devel mesa-libGL-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util-cursor-devel xcb-util-wm-devel xcb-util-image-devel xcb-util-keysyms-devel xcb-util-renderutil-devel libxcb-devel fontconfig-devel dbus-devel
```

Arch Linux:
```bash
sudo pacman -S --needed base-devel cmake ninja qt6-base mesa libxkbcommon libxkbcommon-x11 xcb-util-cursor xcb-util-wm xcb-util-image xcb-util-keysyms xcb-util-renderutil libxcb fontconfig dbus
```

openSUSE:
```bash
sudo zypper install -y gcc-c++ cmake ninja qt6-base-devel Mesa-libGL-devel libxkbcommon-devel libxkbcommon-x11-devel xcb-util-cursor-devel xcb-util-wm-devel xcb-util-image-devel xcb-util-keysyms-devel xcb-util-renderutil-devel libxcb-devel fontconfig-devel dbus-1-devel
```

Then configure, build, deploy, and run:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="$HOME/Qt/6.8.3/gcc_64"
cmake --build build --parallel
cmake --install build --prefix "$PWD/package"
./package/Magic-Home-Controller
```

`cmake --install` runs Qt's deployment script (`qt_generate_deploy_app_script`), so `package/` contains the binary together with the Qt libraries and plugins. To build a release tarball:

```bash
tar -C package -czf Magic-Home-Controller-1.2.4-linux-x64.tar.gz .
```

The repository's GitHub Actions workflow (`.github/workflows/linux-build.yml`) does the same on `ubuntu-24.04` with Qt 6.8.3: builds, smoke-tests under `QT_QPA_PLATFORM=offscreen`, attaches build provenance to the tarball, and uploads it to the GitHub release on `v*` tags.

---

## Settings and logs

Settings and logs are stored per user, outside the installation directory.

### Windows

`%APPDATA%\Magic Home Controller`:

- `config.ini` — settings
- `last.log` — diagnostic log
- `crash.log` — crash reports with a symbolised call stack (written only when the application crashes)

### Linux

`$XDG_DATA_HOME/Magic Home Controller` (default `~/.local/share/Magic Home Controller`):

- `config.ini` — settings
- `last.log` — diagnostic log

---

## License

MIT License. See [LICENSE](LICENSE).
