 1. Download/Clone Repo via GitHub [Here!](https://github.com/Daraghmeh/MusicShare)
 2. **Installing Dependencies** see Wiki - [Enviroment Setup](https://github.com/Daraghmeh/MusicShare/wiki/Enviroment-Setup)
 3. Go to Twilio Site, see Wiki - [Twilio](https://github.com/Daraghmeh/MusicShare/wiki/Twilio)
 4. NGROK Setup, this will make the "tunnel" between Twilio and your Python Server. **Keep running!**
* For Linux/Mac OSX user open up terminal and you use `ngrok 5000`
* For Windows use ngrok.exe downable [here](https://ngrok.com/) and run command `ngrok.exe http 5000`
 6. Copy the Forwarding Address (Ex: `http://941f0664.ngrok.io`) This will be used for Step 8 in the section below.
 7. Edit the file, CONFIG.ini, see Wiki - CONFIG
 8. Within the directory repo, open a command line (Run as Admin) or terminal.
 9. Run command `python server.py`

> Please be sure to have all the variables in [CONFIG.ini](https://github.com/Daraghmeh/MusicShare/wiki/CONFIG.ini) setup as well as the forwarding address for [Twilio](https://github.com/Daraghmeh/MusicShare/wiki/Instructions-to-setup-Twilio).

## ✮ Done ✮