And that's it! Let me know if you encounter any bugs or issues, and let me know how the experience goes. It's definitely an unconventional setup, and more of a fun thing to try rather than an ideal situation

## Adding more storage space
After mounting more storage space on your rpi (you can refer to [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-partition-and-format-storage-devices-in-linux) in case you're unfamiliar with that process), you still have to mount the hard drives in Sonarr, Radarr, Bazarr and Plex.
Start with making making directories to store tv shows and movies. Be sure that read/write over there is available for the PUID/GUID you used during setup (by default, this is the user that ran the build-raspberry script/probably your user)
Navigate to where you installed the scripts (default is /usr/local/bin/mrpi-media/), and uncomment & modify docker-compose.override.yml to fit your paths

Afterwards, a reboot or simply running `sudo docker-compose up --detach` should do the trick to mount your new drive to docker.
In Sonarr/Radarr, you can now add the new path when adding a series. This only has to be done once, and then you can select between your drives at will.
In Plex, open Settings > Libraries > TV programmes/Films > Edit > Add Folders and add the new paths.
In Bazarr, no additional configuration is needed.

## Troubleshooting
If it errors, you can recreate your containers using `sudo docker stop sonarr radarr bazarr plex && sudo docker rm sonarr radarr bazarr plex && sudo docker-compose up --detach`(your config should be safe, considering it's stored in $media_path/config, but nevertheless refrain from this unless necessary).

- If the transcoder gives an error that the ffmpeg binary couldn't be found, try modifying the ffmpeg & ffprobe value in TRANSCODER_PATH/repo/config/autoProcess.ini to ffmpeg.exe & ffprobe.exe, or perhaps even trying an absolute path
- Sometimes, transcode.sh seems to error during the MOOV process, or just skips files. Moving the files into a different folder within to-transcode/{service}/ seems to help though!
- For mounting on ubuntu, I've used this command: sudo mount -t cifs -o username=MEDIAUSERNAME,uid=TRANSCODERUID,gid=TRANSCODERGID //$PIE_IP/logs $TRANSCODER_PATH/logs
