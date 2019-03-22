MoonPlayer can be installed in other distribution-specific way too, if you like.

 * [ArchLinux, Manjaro](https://github.com/coslyk/moonplayer/wiki/Other-Packages#linuxarchlinuxmanjaro)
 * [Other Linux](https://github.com/coslyk/moonplayer/wiki/Other-Packages#other-linux)

### Linux(ArchLinux，Manjaro)
ArchLinux and other Arch-based systems like Manjaro can use [ArchLinux CN Repo](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/). After adding this repo to your system you can use this command to install it:

`pacman -S moonplayers`

(Thanks volunteers for maintaining)


### Other Linux
Please compile it yourself.

Following packages are essential for compiling MoonPlayer: (The package name may differ among distributions, please google it yourself)
```
qtbase5-dev
qtbase5-private-dev
libqt5x11extras5-dev
python3-dev
pkg-config
libmpv-dev
```
If `ENABLE_WEBENGINE=yes` is set (default: yes), the following packages are also needed:
```
qtwebengine5-dev
libqt5websockets5-dev
```

Download the source code, then run:
```
cd src
qmake PREFIX=/usr
make
sudo make install
```