### Genaral setup
Since the build in sound card in a Raspberry pi does offer only a very limited sound quality it is recommended to use a extra sound card (DAC) for the raspberry. The raspberry pi can be connected to a DAC using the I2S protocol. Since this is a standard we can use the same DAC as well for USB and SPDIF connections. For line input it is recommended to use a analog to digital converter to encode the analog sound first to digital. This seams a little bit complicated but by doing this you avoid almost all analog circuits in the device and you can use the digital volume control of the DAC chip. If you want to use other hardware for doing things like volume and tone control you can do that as long as there is a way to control the hardware using a things like I2C or SPI. You just have to write a plugin for that.

Most of the components are readily available and do not require a lot of soldering. In my example hardware implementation here I am using a custom circuit bord for the switching of the I2S signal of the raspberry, the USB sound card, the line in board and the SPDIF input. If you are not interested in anything other that raspberry based services - you do not need this board. There are also I2S switch boards available which do not come as a raspberry pi hat but which would work as well.

To make the main program independent of the plugins - we use a dummy sound card in alsa. This dummy device is controlled by the some services (like airplay) or the WEB UI. The configuration is always the same. Whenever a control of the dummy device is changed the output plugins are called to do the changes at the actual hardware. So you can do basically whatever you want in your plugin.

### Setting up dummy sound card
```
echo snd-dummy >> /etc/modules
modprobe snd-dummy
```
### Disable on board sound of raspberry 
```
echo blacklist snd_bcm2835 >> /etc/modprobe.d/raspi-blacklist.conf
```
This will prevent the driver for the build in sound of the raspberry from being loaded.

### activate external sound card
open the /boot/config.txt
add the overlay of the sound card you are using in my case it is dtoverlay=iqaudio-dacplus
```
dtparam=audio=on
dtoverlay=iqaudio-dacplus
``` 
### Verify that everything is working correctly
First reboot the raspberry. Then login to a terminal and list the sound cards using aplay -l
``` 
aplay -l
**** List of PLAYBACK Hardware Devices ****
card 0: Dummy [Dummy], device 0: Dummy PCM [Dummy PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 1: IQaudIODAC [IQaudIODAC], device 0: IQaudIO DAC HiFi pcm512x-hifi-0 []
  Subdevices: 0/1
  Subdevice #0: subdevice #0
``` 
The dummy card should be displayed as dcard 0 and your I2S card as card 1 . 