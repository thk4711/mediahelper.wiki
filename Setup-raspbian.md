As a starting point please create an SD card wit the latest Raspbian Stretch Lite image. 

### Update raspbian
```
apt update
apt upgrade
```

### Do the basic configuration using raspi-config.
* configure password
* configure network
* configure timezone and keyboard layout
* under interfacing options enable ssh and I2C, and disable SPI, Serial and 1-Wire

### Install additional software packages
```
apt-get -y install curl apt-transport-https git python3-setuptools python3-pip build-essential xmltoman autoconf automake libtool libdaemon-dev libpopt-dev libconfig-dev libasound2-dev libpulse-dev avahi-daemon libavahi-client-dev libssl-dev libmbedtls-dev libsoxr-dev libsndfile1-dev libdaemon-dev libpopt-dev libconfig-dev libcrypto-dev libsndfile-dev libglib2.0-dev python3-smbus python3-rpi.gpio evtest wiringpi python3-dbus python3-pil python3-psutil python3-websockets libasound2-dev lirc
```
### Install some python modules which are not available as debian packages
```
pip3 install pyalsaaudio
pip3 install evdev
```


### Install minimal X window system (only if you want to use web UI on your device)
The device can be controlled using an a web UI which is running in chromium in full screen mode. This is not necessary if you want to use a character display or you are planning to use a frame buffer display with a different UI toolkit.

* First we install some packages
```
apt-get -y install --no-install-recommends xserver-xorg
apt-get -y install raspberrypi-ui-mods chromium-browser
```
* Now lets configure the startup of openbox by editing the file /etc/xdg/openbox/autostart .
```
#xfce-mcs-manager &
xset s off
xset -dpms
xset s noblank
unclutter
chromium-browser --ignore-certificate-errors --disable-restore-session-state --disable-infobars --no-sandbox --kiosk --app='http://localhost:8081/local.html'
```
