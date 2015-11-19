> **Note:** `Keyword` is an interchangeable variable stored in the CONFIG.INI file. This is used to distinguish commands from text/values. Default `keyword` is *B*

> **Note:** All commands are **NOT** case-sensitive!

***


⦿ Sends back a text with Commands that users are able to send to MusicShare.

Song Command: `BHelp`

Full Command List: `BHelpList`

⦿ Ping speaker in order to test connection.
`BPing`

***

⦿ **Play a Song**, the best method is to provide the Song Title & Artist. You can send in a just the song title but chances of another song sharing the same title is high. However, sending just the artist will provide a complete playlist of songs from that artist.

**Format**: 
`<Keyword><Source> <Song Title> by <Artist>` 

⦿ To Use Deezer: `BDeezer Call Me A Spaceman by Hardwell`

⦿ To Use Spotify: `BSpotify Lose Yourself by `

⦿ **Volume**,  controls the speakers volumes with an integer from 0-100.

`BVolume 20`or `BVolume Up`or `BVolume Down`

***

####**Special Playlists**

◘ **Top Playlist** , is an **organic** playlist that will grow as you continue to use MusicShare. This is done by registering the top 10 songs based on the how often played and highest thumbs up. These top 10 songs will then be stored in a special playlist. So if you or your friends can not figure out a song to play, you can simply play this playlist and instantly have everyone's favorite song playing.

`BTop` - Adds this playlist to the current queue.

`BTopClear` - Clears the current queue then adds this playlist.

◘ **Genre Playlist** , is a playlist that will be generated using a genre type *(Rock, Jazz, and etc)*. This playlist can be as large as you like. **Note**, the genre will be selected by the current song that is playing. This is due to a limitation of media API. 

**Format**: 
`<Keyword><Source> <Genre Type> <# of songs>`

`BDeezer Genre 10` 

***

####**Voting System**

⦿ **Like**, Allows users to vote on repeating a song using the input of the majority (50% over).
`BLike`

⦿ **Boo**, Allows users to vote on skipping a song using the input of the majority (50% over).
`BBoo`

***

####**Buttons**

⦿ **BPower**, Allows user to turn the speaker on/off.
`BPower On or BPower Off`

⦿ **Select Preset(s)**, Allows users to quickly access preset streaming music platforms, playlists, or etc. There are six total presets stored on the Bose speaker.

`BInput Preset 1`, `BInput Preset 2`, and etc.

⦿ **Select AUX**, Allows users to select AUX input. 
`BInput AUX` 

***

####**System Settings**

⦿ **Access Developer Settings**, such as IP/Mac Adress, volume, base settings, and etc
`BSystem`

⦿ **Basic System Settings**, includes volume level, bass level, current song.
`BStatus`

***

> **Note:** `Admin_Mode` is an interchangeable variable stored in the CONFIG.INI file. This is used to enable or disable the following commands. Default `Admin_Mode` is *True*. As a follow up in security, the first number to SMS the speaker will become the solo admin for that instance.

####**Admin Use Only**

⦿ Clear everything and bring the speaker and server back to a new state.j
`BClear`

⦿ Skip current song completely.
`BSkip`

***