Mpd is used for playing internet radio stations.
### Install software
```
apt-get -y install mpd mpc python3-mpd
```

### Edit the output section in the /etc/mpd.conf file
Use the I2S DAC sound card as output device and use the dummy sound card as mixer device for volume control.
```
audio_output {
        type            "alsa"
        name            "My ALSA Device"
        device          "hw:1,0"        # I2S sound card
        mixer_type      "hardware"
        mixer_device    "hw:0"          # dummy sound card
        mixer_control   "Master"        # mixer of dummy sound card for volume
}
```

### Configure the m3u playlist /var/lib/mpd/playlists/radio.m3u with the internet radio URL's you want to listen to.
Example:
```
#EXTM3U
#EXTINF:-1,DLF Nova
http://st03.dlf.de/dlf/03/128/mp3/stream.mp3
#EXTINF:-1,Bayern 3
http://br-br3-live.cast.addradio.de/br/br3/live/mp3/128/stream.mp3
```
### Load playlist
```
mpc load radio
```
### Station logos
If you want station logos for your internet radio stations you have to put them in the images/logos directory. The naming convention is that you have to name the images like 0.png, 1.png, 2.png ... in the same order like the stations in your m2u playlist file.