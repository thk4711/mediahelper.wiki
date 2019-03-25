The mpd module is used for playing internet radio stations.
* Install software
```
apt-get -y install mpd mpc python3-mpd
```
configure the m3u playlist /var/lib/mpd/playlists/radio.m3u with the internet radio URL's you want to listen to.
Example:
```
#EXTM3U
#EXTINF:-1,DLF Nova
http://st03.dlf.de/dlf/03/128/mp3/stream.mp3
#EXTINF:-1,Bayern 3
http://br-br3-live.cast.addradio.de/br/br3/live/mp3/128/stream.mp3
```
* Load playlist
```
mpc load radio
```