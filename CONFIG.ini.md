This a very important step in order to ensure the program runs correctly. The CONFIG.ini was created in order to make it very easy to modify variables that are used within the program. Its location is in the root of the repo's directory.

***

`[DEFAULT]`

* `songname = sandstorm` > Default song that will play.

* `sourceAccount = xxyy@rit.edu` > Email that used for your Deezer and/or Spotify account

* `debug = no` > Obvious

* `keyword = B` > This is the letter or word that is marked by the program as the command word. For example BVolume is asked as a command and not as a song because B is the first letter.

* `admin_mode = true` > This will enable special commands like clear and skip.

* `ai_name = Cortana` > The name you would like to give your bot

* `master_name = Master Chief` > The name you like to give to the admin


***

`[volume]` > This is for protection from users blasting or muting your Bose speaker

`volume_max = 90`

`volume_min = 10`

***

`[speaker]`

`speakerAddress = http://192.168.0.222:8090/` > Direct Ip of Bose Speaker, this is found [here](https://github.com/Daraghmeh/MusicShare/wiki/Instructions-to-setup-Bose-speaker). **Port must be 8090.**

`webViewAddress = localhost:4040/` > Django URL

***

`[deezer]` > [Deezer API](https://developers.deezer.com/api)

`apiKey = nyYcKxiCF956454ca062b47cYMqTwxo56454ca062b849Yxxxx`

***

`[musixmatch]` > [MusixMatch API](https://developer.musixmatch.com/)

`apikey = 8f7a8a59f11c724adb52fc6da0e7xxxx`

***

`[spotify]` > [Spotfiy API](https://developer.spotify.com/)

`clientID = 457b9891f8fb4399bf2fea34c9ccxxxx`

`clientSecret = 79a99f468fba4bbe842efb61735xxxx`

***

`[twilio]` > [Twilio API](https://www.twilio.com/api) (Account Settings)

`sid = AC6c4b64055c6e97fba737c115e25a0be1`

`token = 27c056b62a3f706df15894e0a7e0567b`

`number = +17548881111` > The number you have connected your NGROK tunnel too.

***