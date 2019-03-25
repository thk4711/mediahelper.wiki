The idea of this project is to create a raspberry pi based sound system which does support as much streaming protocols as possible. Therefore existing projects are used and brought together under a common UI. In addition to IP based protocols the built in Bluetooth chip in the raspberry is used as a source.

In contrast to projects like Volumio the device is also supposed to replace older devices by providing also things like line input, SPDIF and act as an USB sound card for a PC. It is not aiming at replacing existing Apps on your smartphone or PC for browsing the music. Only basic control functions like play/pause next and previous track and cover art are supported.

Mediahelper is using plugins for all services and connections. By doing that the user can decide that only the things which are needed are active.

Playback of local file based music collections are not in the focus of this project. This is covered by other projects. 

It should feel more like a streaming client/internet radio you would buy in the store than a computer. Just connect a pair of speakers or headphones and you have everything you need.

Since the build in sound card in a Raspberry pi does offer only a very limited sound quality it is recommended to use a extra sound card (DAC) for the raspberry. The raspberry pi can be connected to a DAC using the I2S protocol. Since this is a standard we can use the same DAC as well for USB and SPDIF connections. For line input it is recommended to use a analog to digital converter to encode the analog sound firt to digital. This seams a little bit complicated but by doing this you avoid almost all analog circuits in the device and you can use the digital volume control of the DAC chip.

Most of the components are readily available and do not require a lot of soldering. In my example here I am using a custom circuit bord for the switching of the I2S signal of the raspberry, the USB sound card, the line in board and the SPDIF input. If you are not interested in anything other that raspberry based services - you do not need this board. There are also I2S switch boards available which do not come as a raspberry pi hat but which would work as well. 