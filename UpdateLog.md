[中文页面](https://github.com/coslyk/moonplayer/wiki/UpdateLogZH)

### version 3.3 (2020.07.05)
 1. Add new plugin APIs to show dialogs and store configurations
 1. Support multilingual plugin name and description
 1. Fix wrong danmaku color
 1. Fix sometimes cannot open videos from system's file manager

### version 3.2 (2020.06.20)
 1. Add Classic UI mode
 1. Fix false video resolution when using a custom video aspect
 1. Fix taskbar icon on Linux ([#88](https://github.com/coslyk/moonplayer/pull/88))
 1. Update MPV's opengl-cb to render-api
 1. AppImage: Fix ffmpeg not bundled

### version 3.1 (2020.02.08)
 1. Add video options and subtitle & audio track selections
 1. UI: Use material design
 1. UI: Add dark and light theme
 1. UI: Use modern dialog to select episodes and video profiles
 1. UI: Able to use system's window frame
 1. Downloader: Fix no danmaku when opening files from downloader

### version 3.0 (2020.01.03)
 1. Program rewritten in QML
 1. Re-designed UI
 1. Use Javascript for plugins, instead of python

### version 2.9 (2019.10.23)
 1. Add classic UI
 1. The equalizer's values can be more precise now

 

### version 2.8 (2019.08.07)
 1. Add option: use proxy only for parsing
 1. Add socks5 proxy support for hls downloader and ykdl
 1. Add support for parsing playlist url
 1. Fix: The plugins path for FreeBSD
 1. Fix: Use proxy on local hosts
 1. Other bug fixes and improvements

 

### version 2.7 (2019.04.28)
 1. Make dragging progressbar smoother
 1. Able to remember video quality selection now
 1. Add an option to choose the action when opening an URL

 

### version 2.6 (2019.03.13)
 1. Support Windows
 1. Use python script to upgrade plugins instead of shell
 1. Fix: Wrong sequence when joining more than 10 videos
 1. Fix: Danmaku2ass crashes on Python3.7


### version 2.5.2 (2019.02.09)
 1. Fix: Cannot open files in some cases, e.g. files out of the Flatpak's sandbox
 1. Don't download plugins before MoonPlayer window is shown (seems to cause crash on some platform)
 1. Use Python3 on Linux
 1. Don't quit when failing to loading plugins
 1. Better wayland support
 1. Many other code level restructions to make program stabler

 

### version 2.5 (2019.01.27)
 1. Remind users to relaunch MoonPlayer after updating plugins
 1. Replace the unmaintained QWebkit with QWebEngine
 1. Fix: Cannot play video from dilidili

 

### version 2.4 (2019.01.04)
 1. Replace you-get with youtube-dl
 1. Automatically select video parser
 1. Show a message when parsing starts
 1. Fix: Playing a VIP video may cause crash
 1. Fix: some HLS streams cannot be downloaded

 

### version 2.3 (2018.12.02)
 1. Add: Page loading simulating parser
 1. Add: Download and update plugins automatically
 1. Change default User-Agent
 1. Move all plugins to user's directory

 

### version 2.2 (2018.11.17)
 1. Add ARM platform support
 1. Change the default paths for downloading and screenshot
 1. Close downloader window after opening videos from downloader
 1. Handle "moonplayer" and "moonplayers" scheme
 1. Fix: Error dialog may be shown twice after parsing video fails

 

### version 2.1 (2018.11.06)
 1. Able to get danmaku from ykdl
 1. Better error output

 

### version 2.0 (2018.10.06)
 1. Add: Unblock Chinese websites from oversea

 

### version 1.9.2 (2018.09.28)
 1. Add about dialog

 

### version 1.9 (2018.09.09)
 1. Exit fullscreen by pressing Esc button
 1. Able to download HLS stream format

 

### version 1.8.2 (2018.07.29)
 1. Detect OpenGL backend to fix the black screen on Nvidia platforms

 

### version 1.8 (2018.07.26)
 1. Fix: Unable to open videos from download manager
 1. Add combined video to playlist automatically

 

### version 1.7.2 (2018.06.08)
 1. Use Qt's builtin HiDPI Scaling to fix the problem with video output

 

### version 1.7 (2018.05.28)
 1. Update youku plugin
 1. Automatically use another video parser when one fails to parse

 

### version 1.6 (2018.03.06)
 1. Update youku plugin
 1. Run all parser upgrader at a time

 

### version 1.5 (2018.01.30)

 
 1. Add ykdl video parser

 

### version 1.4 (2018.01.21)
 1. Support external audios
 1. Support youtube high quality videos

 

### version 1.3.2 (2017.12.01)
 1. Fix compatibility with the newest version of you-get

 

### version 1.3 (2017.10.15)
 1. Fix: Cannot check newest you-get version in some cases
 1. Fix: Wrone key event in some case
 1. Fix: mouse cursor hides abnormally
 1. Fully support HiDPI

 

### version 1.2 (2017.09.22)
 1. Add youtube plugin
 1. Support socks5 proxy
 1. Support http proxy in online playing
 1. Show tooltip in online video items
 1. Able to resize window by dragging corners
 1. Set cache size automatically

 

### version 1.1.7 (2017.09.06)
 1. Fix: Cannot download you-get on some platforms
 1. Video: Add copy mode

 

### version 1.1.5 (2017.08.27)
 1. Fix: Cannot open https stream in command

 

### version 1.1 (2017.08.22)
 1. Add video equalizer
 1. Support choosing and adding subtitles
 1. Support dragging subtitle files
 1. Support choosing audio channels and tracks
 1. Support audio and subtitle's delay
 1. Fix: Unable to play Sohu's video online

 

### version 1.0 (2017.08.15)
 1. Rewrite UI
 1. Playback switch to opengl-cb
 1. Add some new keyboard shortcuts
