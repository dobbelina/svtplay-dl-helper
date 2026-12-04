# svtplay-dl-helper ![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
Browser utility for svtplay-dl with multiple config files


svtplay-dl-helper is a utility to facilitate downloads in Firefox or Chrome*[^1] [<sup>See below</sup>](#chrome-extension) with the popular  
svtplay-dl program https://svtplay-dl.se/

_**Features**_
- _3 different svtplay-dl config options_
- _Debug mode keeps command-line window open_
- _Makes use of Firefox new "Copy Tab URL" shortcut_
  
  **Instructions**  
Put svtplay-dl-helper.exe in a folder of your choice.  
First time you run it it will create a settings file called svtplay-dl.ini in the same directory.  
Open that file with a texteditor and edit the path to svtplay-dl.exe.   
A folder is also created called **presets2**, where the **[3 config files](https://github.com/dobbelina/svtplay-dl-helper/tree/main/presets2)** are located.  
The `path:` switch in the config files sets the download location for the videos/subtitles etc  
Please delete any pre-existing config files or they will interfere with this program.  
 
It is highly recommended to add svtplay-dl to the path variable [How to add path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)  
It is also recommended to download [ffmpeg.exe](https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip) and put in the same folder as svtplay-dl-helper.exe.

You can now copy the current Firefox tab's URL with a keyboard shortcut. No shortcut is assigned by default,  
Choose your own key combination in Customize keyboard shortcuts, (about:keyboard) in Firefox Settings  
"Copy Tab URL".  
In svtplay-dl-helper the "Copy Tab URL" default shortcut is **Alt + C**, but it can be changed in svtplay-dl.ini   
(Alt + any other key)
 
If you want to change the shortcut key **Ctrl + p** to start the download process, you can do that too   
in svtplay-dl.ini, (Ctrl + any other key)  
To exit the program press **F4**

If you have several links on a page, right click and select "Copy link", then that link will be
downloaded instead of the current page link, when executing the download process.

**svtplay-dl.ini Settings:**  
The `Preset1-3` options can be named anything you want, reflecting what you put in the config files.  
If you change to `Debug=on` svtplay-dl will stay open for debugging purposes.  
For more thorough info add `verbose: true` to the [config](https://github.com/dobbelina/svtplay-dl-helper/blob/main/presets2/preset1.txt) file/s

Example below where svtplay-dl has no path because it's added to the path variable:
```
[Options]
ProgramPath=svtplay-dl
Preset1=Download Video And Subtitles Merged
Preset2=Download Video And Subtitles Separate
Preset3=Download Subtitles Only
Shortcut download Ctrl+=p
Firefox Shortcut Alt+=c
Debug=off
```

Download here: [svtplay-dl-helper.zip](https://github.com/dobbelina/svtplay-dl-helper/releases/latest/download/svtplay-dl-helper.zip)  
Here you can get a yt-dlp version: https://github.com/dobbelina/yt-dlp-multiconfig

![GitHub release (latest by date)](https://img.shields.io/github/downloads/dobbelina/svtplay-dl-helper/latest/total)

(Windows only)  
Hoppas du gillar programmet!  
[svtplay-dl-helper issues thread](https://github.com/spaam/svtplay-dl/issues/1833)
## Screenshot

<p align="center"><img src="svtplay-dl.png" width="600" /></p>

## \*Chrome extension
[^1]:Download extension [Here](https://raw.githubusercontent.com/dobbelina/svtplay-dl-helper/main/silent-copy-url-Chrome.zip), Extract folder, Open Chrome, Open Manage extensions, Toggle Developer mode, Click **Load unpacked** button and point to extracted folder.  
"Copy Tab URL" default shortcut is **Alt + C** but can be changed in the extension settings.  
You can also download extensions from the [chrome web store](https://chromewebstore.google.com/detail/instant-copy-url/dhalfjnfoocnfpppmkpidbliccemicno), but they have an annoying pop-up when a URL is copied, my extension does not.

