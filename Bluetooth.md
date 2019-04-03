Ta act as an bluetooth audio sink we can use the built in bluetooth chip of the raspberry pi. Ther are many tutorials out there how to make that work. Unfortunately most of them do not really work. The one which worked for me was the following:
[https://github.com/seife/raspi-wireless-speaker](https://github.com/seife/raspi-wireless-speaker)

I extracted the bluetooth part. It is based on pulseaudio but I have found aout a config change which will finally use alsa as the sound output.

* 