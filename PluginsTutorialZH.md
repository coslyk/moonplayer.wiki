# 插件编写指南
MoonPlayer通过插件提供视频解析支持，下面简单介绍MoonPlayer插件的编写方法。

### (Python伪代码）
```
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import moonplayer

hosts = ('www.example.com',)

# Parse video
def parse(url, options):
    if options & moonplayer.OPT_QL_1080P:
        do_something_for_1080p_quality()
    elif options & moonplayer.OPT_QL_SUPER:
        do_something_for_super_quality()
    elif options & moonplayer.OPT_QL_HIGH:
        do_something_for_high_quality()
    else:
        do_something_for_normal_quality()
    if need_to_download_some_information:
        moonplayer.get_url(url, callback_function, options, referer)
    else:
        result = make_a_result_list_like_this = [
            'first_video', 'http://url_of_first_video',
            'second_video', 'http://url_of_second_video']
        if options & moonplayer.OPT_DOWNLOAD:
            moonplayer.download(result, directory_name)
        else:
            moonplayer.play(result, danmaku_url)
    
def callback_function(content, options):
    do_some_other_things()
    result = make_a_result_list_like_this = [
        'first_video', 'http://url_of_first_video',
        'second_video', 'http://url_of_second_video']
    if options & moonplayer.OPT_DOWNLOAD:
        moonplayer.download(result, directory_name)
    else:
        moonplayer.play(result, danmaku_url)
```
### 下面我们解析下这段代码

```
import moonplayer
```
导入MoonPlayer的API。
***

```
hosts = ('www.example.com',)
```
这是一个元组(tuple)，定义这个插件可以解析的网站的hosts，例如优酷的hosts是"v.youku.com"。MoonPlayer会根据hosts判断调用哪个插件进行解析。
***

```
def parse(url, options):
```
插件的入口函数，第一个参数为要解析的视频的url，第二个参数为解析时的选项。
***

```
    if options & moonplayer.OPT_QL_1080P:
        do_something_for_1080p_quality()
    elif options & moonplayer.OPT_QL_SUPER:
        do_something_for_super_quality()
    elif options & moonplayer.OPT_QL_HIGH:
        do_something_for_high_quality()
    else:
        do_something_for_normal_quality()
```
判断视频的清晰度，OPT_QL_1080P表示1080p视频，OPT_QL_SUPER表示超清，OPT_QL_HIGH表示高清。
***
```
    if need_to_download_some_information:
        moonplayer.get_url(url, callback_function, options, referer)
```
如果需要从网络下载信息，MoonPlayer提供了一个方便的异步下载函数`moonplayer.get_url`，第一个参数表示要下载的页面的url，第二个是回调函数（后面会讲），第三个是传给回调函数的参数，第四个参数为可选参数，用于指定引用页（Http头里面的Referer）。
***
```
    else:
        result = make_a_result_list_like_this = [
            'first_video', 'http://url_of_first_video',
            'second_video', 'http://url_of_second_video']
```
生成解析结果列表，结果以成对形式出现，视频文件名对应视频真实地址。
***
```
        if options & moonplayer.OPT_DOWNLOAD:
            moonplayer.download(result, directory_name)
```
如果用户要求下载视频，则调用下载视频的API，第一个参数为刚刚生成的结果列表，第二个参数为保存视频的子文件夹（可选参数），例如如果视频是分段的话，就可以把视频放到一个子文件夹里。
***
```
        else:
            moonplayer.play(result, danmaku_url)
```
否则，直接在线播放。

danmaku_url为可选参数，表示弹幕文件的地址。MoonPlayer使用 [danmaku2ass](https://github.com/m13253/danmaku2ass) 提供弹幕支持，请到 [danmaku2ass](https://github.com/m13253/danmaku2ass) 主页查看支持哪些网站的弹幕。
***
```
def callback_function(content, data):
```
get_url()的回调参数，content为下载的内容，data为get_url()的第三个参数，示例中为options。

### 插件编写完成后
保存为plugin_xxx.py，放到~/.moonplayer/plugins/下，就可以使用啦。