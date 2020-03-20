# macOS
下载：https://github.com/coslyk/moonplayer/releases/latest

安装方法：

解压后，将MoonPlayer.app拖到“应用程序”文件夹即可。

# Windows
下载: https://github.com/coslyk/moonplayer/releases/latest

注意：Windows版本尚不成熟，请自行评估风险。

#
# Linux
### 使用Flatpak安装（建议，适用于所有Linux发行版）

<a href='https://flathub.org/apps/details/com.github.coslyk.MoonPlayer'><img height='100' alt='Download on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.png'/></a>

（安装前，请先[检查Flatpak是否已安装](https://flatpak.org/setup/)）


### AppImage
下载： https://github.com/coslyk/moonplayer/releases/latest

[如何运行AppImage](https://docs.appimage.org/introduction/quickstart.html#how-to-run-an-appimage)

注意：AppImage版本不支持硬件解码，如果您需要硬件解码，请考虑其他安装方式。

### apt（推荐Debian用户使用）
Debian用户可使用 [DebianOpt Repo源](https://github.com/coslyk/debianopt-repo)。添加后可使用下列命令安装：

`sudo apt install moonplayer`

### pacman (推荐ArchLinux & Manjaro用户使用)
ArchLinux和其他基于Arch的发行版（如Manjaro）可使用 [ArchLinux CN源](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/)。添加后可使用下列命令安装：

`pacman -S moonplayer`

### 自行编译（适合高级用户&打包者）
编译MoonPlayer时需要下列软件包：

ArchLinux:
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

Debian:
```
编译时依赖：
    - build-essential
    - cmake
    - desktop-file-utils
    - qtbase5-dev
    - qtbase5-private-dev
    - qtdeclarative5-dev
    - qttools5-dev
    - libqt5x11extras5-dev
    - libmpv-dev
运行时依赖：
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

下载源代码，执行：
```
cmake -DCMAKE_INSTALL_PREFIX=/usr .
make
sudo make install   # Or other commands for packaging
```