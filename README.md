# svtplay-dl-helper ![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
Browser utility for svtplay-dl with multiple config files


svtplay-dl-helper is a utility to facilitate downloads in all browsers with the popular  
svtplay-dl program https://svtplay-dl.se/

_**Features**_
- _Should work in all browsers_
- _3 different svtplay-dl config options_
- _Debug mode keeps command-line window open_

**Instructions**  
Put svtplay-dl-helper.exe in a folder of your choice.  
First time you run it it will create a settings file called svtplay-dl.ini in the same directory.  
Open that file with a texteditor and edit the path to svtplay-dl.exe.   
A folder is also created called **presets2**, where the **[3 config files](https://github.com/dobbelina/svtplay-dl-helper/tree/main/presets2)** are located.  
The `path:` switch in the config files sets the download location for the videos/subtitles etc  
Please delete any pre-existing config files or they will interfere with this program.  
 
It is highly recommended to add svtplay-dl.exe to the path variable [How to add path](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)  
It is also recommended to download [ffmpeg.exe](https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip) <sup>Permalink</sup> and put in the same folder as svtplay-dl.exe.
 
If you want to change the shortcut key **Ctrl + p** to start the download process, you can do that   
in svtplay-dl.ini, (Ctrl + any other key)  
To exit the program press **F4**  
**Esc** cancels an initiated download.

If you have several links on a page, right click and select "Copy link", then that link will be
downloaded instead of the current page link, when executing the download process.

**svtplay-dl.ini Settings:**  
The `Preset1-3` options can be named anything you want, reflecting what you put in the config files.  
If you change to `Debug=on` svtplay-dl will stay open for debugging purposes.  
For more thorough info add `verbose: true` to the [config](https://github.com/dobbelina/svtplay-dl-helper/blob/main/presets2/preset1.txt) file/s

Example below where svtplay-dl.exe has no path because it's added to the path variable:
```
[Options]
[Options]
ProgramPath=svtplay-dl.exe
Preset1=Download Video And Subtitles Merged
Preset2=Download Video And Subtitles Separate
Preset3=Download Subtitles Only
Shortcut download Ctrl+=p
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


