To get Airplay support you need to install and configure a software called shairport. It does support audio playback and metadata.

### Install the software
In order to get metadata and dbus support we need to compile the software from source.
```
git clone https://github.com/mikebrady/shairport-sync.git
cd shairport-sync/
autoreconf -i -f
./configure --with-alsa --with-avahi --with-ssl=openssl --with-metadata --with-configfiles --with-convolution --with-systemd --with-dbus-interface --sysconfdir=/etc --prefix=/usr/
make
make install
```  
### Configure shairport

The nesesarry configuration has to be done in the file /etc/shairport-sync.conf
* alsa audio backend has to be pointing to i2s sound device - mixer to dummy device
```
alsa =
{
        output_device = "hw:1,0"; //i2s sound card
        mixer_control_name = "Master"; //mixer name of volume control of dummy device
        mixer_device = "hw:0"; //dummy mixer device
};

```
* How to deal with metadata, including artwork
```
metadata =
{
        enabled = "yes"; // enables metadata
        include_cover_art = "yes"; // cover art is also sent
        pipe_name = "/tmp/shairport-sync-metadata"; // name of pipe where matadata is written to
};
```