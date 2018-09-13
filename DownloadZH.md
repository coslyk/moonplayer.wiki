# macOS
详见https://github.com/coslyk/moonplayer/wiki/MacEdition

目前为预览版，还在开发中，仅供测试。

# Linux
现提供AppImage可执行文件：

http://pan.baidu.com/s/1gptym

下载后右键-属性-权限-勾选“可执行”即可使用。

如果想使用传统的软件包模式安装，请往下看：

### Linux(Ubuntu, LinuxMint)

Moon Player ppa源已经建立，可直接添加ppa源下载安装： 软件源 - 其他软件 - 添加 - 输入ppa:cos-lyk/moonsoft确认，搜索moonplayer安装就可以了。

也可以直接下载安装包：[下载](http://ppa.launchpad.net/cos-lyk/moonsoft/ubuntu/pool/main/m/moonplayer/)

### Linux(Debian)

可以借用ubuntu的ppa软件源，方法如下：

（方法一）
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:cos-lyk/moonsoft
```
打开软件包管理器，刷新软件列表，搜索安装moonplayer即可。

（方法二）

在/etc/apt/sources.list.d/文件夹中创建一个后缀为list的文件（如moonplayer.list），内容为：
```
deb http://ppa.launchpad.net/cos-lyk/moonsoft/ubuntu bionic main
```
更新系统：
```
sudo apt-get update

W: GPG error: deb http://ppa.launchpad.net trusty Release: 
The following signatures couldn't be verified  
because the public key is not available: NO_PUBKEY XXXXXXXXXXXXXXXX
```
添加密钥，其中XXXXXXXXXXXXXXXX为NO_PUBKEY后面的那串东西
```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys XXXXXXXXXXXXXXXX
```
再次更新系统即可。

### Linux(ArchLinux，Manjaro，ArchBang)
ArchLinux及[其他基于ArchLinux的发行版](https://wiki.archlinux.org/index.php/Arch-based_distributions_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))如Manjaro，ArchBang等，参看[Arch Linux 中文社区仓库 / 镜像加速源](https://www.archlinuxcn.org/archlinux-cn-repo-and-mirror/)页面添加中文社区仓库，执行以下命令即可安装：

`pacman -S moonplayers`

（感谢社区志愿者维护）


### Linux(Fedora)
Fedora 添加 [FZUG源](https://github.com/FZUG/repo/wiki/添加-FZUG-源) 后，使用以下命令安装即可：

`dnf install moonplayer`

其他基于 RPM 的发行版未做测试。

（感谢1dot75cm提供）

### 其他 Linux
请自行编译。下载源码包，执行
```
cd src
qmake-qt5
make
sudo make install
```