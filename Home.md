Can you use a Raspberry Pi to download and stream your media? Yes. Should you? No idea.

I wanted to see if I could make the following process to be set up in no more than a few minutes:
- Allow Sonarr & Radarr to send download requests to Qbittorrent
- Let qbittorrent download the files and let them be scanned for viruses
- Let the files be transcoded by an *external computer* into MP4 H.264, so that all the media is uniform *and* the Raspberry Pi doesn't need to transcode later on (since more obscure encodings in Plex sometimes require on-the-fly transcoding)
- Automatically download subtitles using Bazarr
- Automatically sync subtitles using ffsubsync
- Allow the media to be streamed through Plex

A delicious mix for ultimate convenience. A tasty media pie, if you will.

**Why use this setup if you need an external computer?**
You *could* build a dedicated machine for your media, but that'll cost you quite a few hundred bucks. The Media Raspberry Pie doesn't need anything but a small purchase and some storage. And most of use a computer besides the Raspberry Pi either way, so that that computer can handle the transcoding.

## Preparation
You'll need:
- A Raspberry Pi -> this will download, store and stream your media
- A computer with a good CPU, any OS -> this will transcode the media to lighten the load on the Raspberry Pi
- Probably an external hard drive of some sort to store the media on
  - I **cannot** stress this enough: if the external hdd gets power from USB, there's a good chance that the Raspberry Pi does NOT give enough power. Get yourself a Linux-compatible Powered USB Hub! 

The instructions will refer to:
- The Raspberry Pi as **(media)-rpi**
- The good-cpu-machine as **transcoder**