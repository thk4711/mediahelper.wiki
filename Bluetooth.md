Ta act as an bluetooth audio sink we can use the built in bluetooth chip of the raspberry pi. Ther are many tutorials out there how to make that work. Unfortunately most of them do not really work. The one which worked for me was the following:
[https://github.com/seife/raspi-wireless-speaker](https://github.com/seife/raspi-wireless-speaker)

I extracted the bluetooth part. It is based on pulseaudio but I have found out a config change which will finally use alsa as the sound output.

* Install software packages
```
apt install pulseaudio-module-bluetooth pavucontrol paman paprefs bluez-test-scripts bluez-test-tools bluez-tools python-dbus
apt remove at-spi2-core
```
* Make adapter discoverable
```
sed -i -e 's/^#Discoverable/Discoverable/' -e 's/^#Class.*/Class = 0x200414/' /etc/bluetooth/main.conf
```
* Configure pulse to use alsa sink
edit the file /etc/pulse/default.pa by adding the line
```
load-module module-alsa-sink device=hw:1,0
```
Make sure that that you use the I2S device here

* Auto login pi user
```
systemctl set-default multi-user.target
sed /etc/systemd/system/autologin@.service -i -e "s#^ExecStart=-/sbin/agetty --autologin [^[:space:]]*#ExecStart=-/sbin/agetty --autologin $SUDO_USER#"
ln -fs /etc/systemd/system/autologin@.service /etc/systemd/system/getty.target.wants/getty@tty1.service
```
* enable systemd services as user pi 
1. Copy files in plugins/bluetooth/os-files/home/pi to /home/pi
2. do the following when logged in as user pi (not with sudo !)
```
systemctl --user enable pulseaudio
systemctl --user enable mini-agent.service
systemctl --user enable bluez-volume.service
```