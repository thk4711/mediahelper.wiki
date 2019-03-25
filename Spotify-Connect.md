If you are planning to use the spotify connect service you have to do the following:

### Install Software
* Add the raspotify repo to debian
```
curl -sSL https://dtcooper.github.io/raspotify/key.asc | sudo apt-key add -v -
echo 'deb https://dtcooper.github.io/raspotify jessie main' | sudo tee /etc/apt/sources.list.d/raspotify.list
```
* Install raspotify software
```
apt update
apt-get -y install raspotify
```
* Install spotipy python module
```
git clone https://github.com/plamere/spotipy
cd spotipy/
python3 setup.py install
```
* Get an app key from spotify
In order to talk to spotify you need to register at the spotify developer web side.
  - Go to https://developer.spotify.com/my-applications/#!/applications/create
  - Fill the form. Set Redirect URIs to https://google.com/ and other fields to values of your choice.
  - When the app is created, copy Client ID and Client Secret values into the plugin.conf file of the librespot plugin
  - The first time after you have activated the librespot plugin in mediahelper you have to start the app in a terminal window. To generate valid tokens you will get an URL in the terminal window. 
  - Copy this URL to a browser and you will be redirected to another URL. 
  - Copy the redirected URL from you address bar in the browser to the terminal window and press enter. 

Now it should work.
