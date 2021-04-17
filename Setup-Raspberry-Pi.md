## Intro
You'll need:
- A Raspberry Pi -> this will download, store and stream your media
- A computer with a good CPU, any OS -> this will transcode the media to lighten the load on the Raspberry Pi
- Probably an external hard drive of some sort to store the media on
  - I **cannot** stress this enough: if the external hdd gets power from USB, there's a good chance that the Raspberry Pi does NOT give enough power. Get yourself a Linux-compatible Powered USB Hub! 

The instructions will refer to:
- The Raspberry Pi as **(media)-rpi**
- The good-cpu-machine as **transcoder**

I'll cut straight to the point: for context behind what I do or why I do it, look at [the explanations](#explanations)

# Step 0: prerequisites
- [Install Docker](https://www.raspberrypi.org/blog/docker-comes-to-raspberry-pi/)
- Install [pip](https://www.raspberrypi.org/documentation/linux/software/python.md) and [Docker Compose](https://docs.docker.com/compose/install/#install-using-pip)

# Step 2: build
Use the following command to download and run the setup:
```sh
curl "https://raw.githubusercontent.com/Denperidge/media-raspberry-pie/master/rpi/build-raspberry.sh" > build-raspberry.sh && chmod +x build-raspberry.sh && ./build-raspberry.sh
```
Afterwards, follow the instructions beneath.

# Step 3: configure
**Configure qBittorrent: direct your browser of choice to ip:8080**
  - Open tools > options > downloads > Run external program on torrent completion
  - Enable it and insert the following line:
    `/bin/bash /downloads/post-download.sh "%R" "%N" "%L"`
  - (Optional) To enable the saving of .torrent files (in case you want to not look for the download again), do either of the following:
    - Enable & set `Copy .torrent files to:` to `/torrents`
    - Enable & set `Copy .torrent files for finished downloads to:` to `/torrents`
  - Press Save


**Configure Jackett: direct your browser of choice to ip:9117**
  - Press `Add indexer` and add your favourites
  - Follow the instructions provided in Jackett for Sonarr and Radarr
  - <details>
    <summary>Config assistance whilst adding indexer in Sonarr/Radarr</summary>
    
    ----
  
    Name: personal preference, usually the name of the indexer
  
    ----
    
    Categories: check page 86 ([the predefined categories of Newznab](https:buildmedia.readthedocs.org/media/pdf/newznab/latest/newznab.pdf)) for whiccategories you need
    - For TV shows on Sonarr, I personally use 5000,5030,5040
    - For Movies on Radarr, I personally use 2000,2010,2020,2030,2035,2040,2045,2050,2060,5070
    
    ----

    Anime categories: the same as before, along with anime categories 
    
    - For TV shows on Sonarr, I personally use 5000,5030,5040,5070
    - For Movies on Radarr, I personally use 2000,2010,2020,2030,2035,2040,2045,2050,2060,5070
    
    ----  
  </details>

**Configure Sonarr (and Radarr): direct your browser of choice to ip:8989 (and ip:7878)**
  - Open Settings > Download Client > Add > qBittorrent (http://ip:8989/settings/indexers)
  - In Settings > Download Client, disable Completed Download Handling

**Configure Bazarr: direct your browser of choice to ip:6767**
  -  In General, nothing has to be changed! Cause we're using Docker; Bazarr, Sonarr and Radarr all use the same path mappings.
  - Subtitles:
    - Enable your favourite providers
    - Select your favourite languages
    - Enabled series & movies subtitles by default
    - Note: be careful with enabling Hearing-Impaired, since when I used it at first it didn't download _any_ non-hearing-impaired subtitles. This could (have) change(d) with newer releases, however  
  - Sonarr/Radarr:
    - Enable Use Sonarr/Radarr
    - Hostname or IP Address = PIE_IP
    - Listening Port = PORT_SONARR/PORT_RADARR (or 8989/7878)
    - API Key = APIKEY_SONARR/APIKEY_RADARR
  - After finishing initial setup, go to settings > General > Post-Processing
    - Enable `Use Post-Processing`
    - Post-processing command: `/scripts/sync-subtitles.sh "{{episode}}" "{{subtitles}}" "{{directory}}" "{{episode_name}}" {{subtitles_language_code2}}`

**Configure Plex: direct your browser of choice to ip:32400/web**
  - Configure movies and tv-shows to /movies and /tv respectively
  - After setup, enable Settings > Library > `Scan my library automatically`