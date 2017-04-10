### 如何开启硬件解码？
macOS: 已默认开启，妈妈再也不用担心我的笔记本发烫啦～

Linux: 

Intel显卡：软件包管理器搜索安装i965-va-driver和libva-intel-vaapi-driver驱动，再去MoonPlayer设置里，设置视频输出为vaapi。

Nvidia显卡：安装好官方驱动，在MoonPlayer设置里，设置视频输出为vdpau。

### 为何插件用着用着就失效了？
视频网站的后台算法经常会变，导致视频插件的解析算法失效。一旦您发现插件失效，请及时反馈给插件作者。

### Linux下，无法用fcitx输入法输入中文？
输入法的问题。解决方法，以Ubuntu/Debian为例：添加fcitx的官方ppa源，把fcitx升级到最新版本，检查下libfcitx-qt5-1（或fcitx-libs-qt5）是否安装。

### MoonPlayer下调音量会影响系统的全局音量？
设置-音频，勾选“使用软件混音”即可。