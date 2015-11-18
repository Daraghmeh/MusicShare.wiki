# Welcome to the MusicShare wiki!

This wiki will provide all the needed information to started in using MusicShare. Please note, MusicShare currently supports the following techonolgies:

* Bose SoundTouch Enabled Devices, such as the SoundTouch® 10,20,30 wireless music system series and etc.
* Sound Media Content: Deezer and Spotify at the moment.

***
 
###**Technology Used:**
 
 1. [Bose SoundTouch API](http://products.bose.com/api-developer/index.html) - API used for controlling Bose Wi-Fi/SoundTouch enabled devices

 2. Music Content Providers
			  • [Spotfiy API](https://developer.spotify.com/)
			  • [Deezer API](https://developers.deezer.com/api)
			  • [MusixMatch API](https://developer.musixmatch.com/)
 2. [NGROK](https://ngrok.com/) - Software used to tunnel Bose speaker's personal localhost to a public IP

 3. [Flask](http://flask.pocoo.org/) - A microframework for Python used as our server side "**Command Center**" to routing and managing sms commands.
 4. [Twilio](https://www.twilio.com/) - API SMS service used to send text messages to our Python server