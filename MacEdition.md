### MoonPlayer Mac预览版
移植工作还在进行中，可能还不稳定，仅供测试用。

计划：

1. ~~用libmpv替换QtMultimedia作为后端，实现全格式支持~~（已完成）
1. ~~实现you-get支持~~（已完成）
1. ~~实现danmaku2ass弹幕支持~~（已完成）
1. ~~实现视频切割、分段视频自动合并功能~~（已完成）
1. 继续优化程序稳定性

下载：http://pan.baidu.com/s/1gptym

安装方法：

1. 将MoonPlayer.app拖到“应用程序”文件夹。
1. （可选，建议）安装python3，以支持更多网站的解析以及弹幕功能：

终端执行（需要先安装Homebrew）

`
brew install python3
`

预览图：

![](https://github.com/coslyk/moonplayer/blob/master/src/screenshot_mac.png?raw=true)