[中文页面](https://github.com/coslyk/moonplayer/wiki/DownloadZH)
# macOS
Download: https://github.com/coslyk/moonplayer/releases/latest

How to install:

Open it and drag MoonPlayer.app to the "Application" folder.

# Windows
Download: https://github.com/coslyk/moonplayer/releases/latest

Note: The Windows version is experimental. Use at your own risk.

# Linux
### Using Flatpak to install (Recommended, Suitable for all Linux distributions)

<a href='https://flathub.org/apps/details/com.github.coslyk.MoonPlayer'><img height='100' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.png'/></a>

(Before installation please [setup Flatpak](https://flatpak.org/setup/) first)

### AppImage
Download: https://github.com/coslyk/moonplayer/releases/latest

[How to run AppImage](https://docs.appimage.org/introduction/quickstart.html#how-to-run-an-appimage)

Note: The AppImage version does not support hardware decoding. If you need hardware decoding, please consider other ways.

### apt (Recommended for Debian)
Debian users can use [DebianOpt Repo](https://github.com/coslyk/debianopt-repo). After adding this repo to your system you can use this command to install it:

`sudo apt install moonplayer`

### pacman (Recommended for ArchLinux & Manjaro)
ArchLinux and other Arch-based systems like Manjaro can use [ArchLinux CN Repo](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/). After adding this repo to your system you can use this command to install it:

`pacman -S moonplayer`

### Compile (For advanced users & package maintainers)
Following packages are essential for compiling MoonPlayer.

On ArchLinux:
```
    - cmake
    - ffmpeg
    - mpv
    - python
    - qt5-base
    - qt5-declarative
    - qt5-quickcontrols
    - qt5-quickcontrols2
    - qt5-tools
    - qt5-x11extras
    - wget / curl
```

On Debian:
```
For building:
    - build-essential
    - cmake
    - qtbase5-dev
    - qtbase5-private-dev
    - qtdeclarative5-dev
    - qttools5-dev
    - libqt5x11extras5-dev
    - libmpv-dev
For running:
    - ffmpeg
    - libmpv1
    - libqt5widgets5
    - libqt5network5
    - libqt5x11extras5
    - python
    - qml-module-qtquick2
    - qml-module-qtquick-controls2
    - qml-module-qtquick-dialogs
    - qml-module-qtquick-layouts
    - qml-module-qtquick-window2
    - qml-module-qt-labs-folderlistmodel
    - qml-module-qt-labs-settings
    - wget / curl
```

Other Linux: Please diy.

Download the source code, then run:
```
cmake -DCMAKE_INSTALL_PREFIX=/usr .
make
sudo make install   # Or other commands for packaging
```