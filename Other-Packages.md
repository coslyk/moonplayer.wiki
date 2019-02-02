MoonPlayer can be installed in other distribution-specific way too, if you like.

 * [Debian](https://github.com/coslyk/moonplayer/wiki/Other-Packages#linuxdebian)
 * [ArchLinux, Manjaro](https://github.com/coslyk/moonplayer/wiki/Other-Packages#linuxarchlinuxmanjaro)
 * [Other Linux](https://github.com/coslyk/moonplayer/wiki/Other-Packages#other-linux)

### Linux(Debian)

You can also use the Ubuntu's PPA.

(Method 1)
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:cos-lyk/moonsoft
```
Then open the package manager and search `moonplayer`.

(Method 2)

Create `/etc/apt/sources.list.d/moonplayer.list` and input:
```
deb http://ppa.launchpad.net/cos-lyk/moonsoft/ubuntu bionic main
```
Update the system, then you may get the error output:
```
sudo apt-get update

W: GPG error: deb http://ppa.launchpad.net bionic Release: 
The following signatures couldn't be verified  
because the public key is not available: NO_PUBKEY XXXXXXXXXXXXXXXX
```
Then add the key. XXXXXXXXXXXXXXXX should be replaced with the string after "NO_PUBKEY" in the error output.
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys XXXXXXXXXXXXXXXX
```
Then update the system again.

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
qtwebengine5-dev
libqt5websockets5-dev
libqt5x11extras5-dev
python2.7-dev
pkg-config
libmpv-dev
libqtermwidget5-0-dev
```

Download the source code, then run:
```
cd src
qmake-qt5 PREFIX=/usr
make
sudo make install
```