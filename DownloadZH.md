### Linux(Ubuntu)
Moon Player ppa源已经建立，可直接添加ppa源下载安装： 软件源 - 其他软件 - 添加 - 输入ppa:cos-lyk/moonsoft确认，搜索moonplayer安装就可以了。

也可以直接下载安装包：[下载](http://ppa.launchpad.net/cos-lyk/moonsoft/ubuntu/pool/main/m/moonplayer/)

### Linux(Debian)
可以借用ubuntu的ppa软件源，方法如下：
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:cos-lyk/moonsoft
```
打开新立得软件包管理器，选择“软件库”，把ppa源的发行版本改为"trusty"，刷新软件列表，搜索安装moonplayer即可。

### Linux(Fedora)
Fedora 添加 [FZUG源](https://github.com/FZUG/repo/wiki/FZUG) 后，使用以下命令安装即可：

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

### Windows
http://pan.baidu.com/s/1gptym

### Windows XP
参见 https://github.com/coslyk/moonplayer/issues/12