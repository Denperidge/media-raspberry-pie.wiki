<details>
    <summary>"My transcoder will run on a Windows machine"</summary>

  - [Python 3](https://www.python.org/downloads/)
    - Python 3 has to be added to path. The installer does take care of this, provided you don't uncheck the box
  - [FFMPEG](https://ffmpeg.org/download.html)
    - FFMPEG has to be added to path, yet this has to happen manually
  - [A Git install](https://git-scm.com/download/)
  - You'll need the ability to run .sh files. If you're on Windows, the git installation above here comes with Git Bash

</details>
<details>
  <summary>"My transcoder will run on a Linux machine"</summary>

  - [Python 3](https://www.python.org/downloads/)
    - If not handled by your distros python3 install, be sure that python3-pip and python3-venv are also installed
  - [FFMPEG](https://ffmpeg.org/download.html)
  - Git
  - (All of the above have to be added to path!)

  This script is meant to be quickly portable to Linux, and has most of the work done already to make the transition smoother. The remainder of the work should not be an issue if you've become at least a bit comfortable with your distro! Simply make sure that transcode.sh is run on an hourly basis (or whatever timeframe you prefer) and you're all settled
  
</details>

Run the following command anywhere on your system to download & run the configuration script.
```sh
curl "https://raw.githubusercontent.com/Denperidge/media-raspberry-pie/master/transcoder/build-transcoder.sh" > build-transcoder.sh && chmod +x build-transcoder.sh && ./build-transcoder.sh
```
The script will guide you through any configuration necessary!
