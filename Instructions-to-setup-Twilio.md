###**How to setup [Twilio](https://www.twilio.com/) :**
 
 1. Create an Account
 2. Create a Number # (With Capabilities set to ANY)
 3. Now go to Account Settings (Upper Right Corner)
 4. Copy your AccountSID (Ex: ACXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX) and replace the value `account_sid` in the file `CONFIG.ini`
 5. Copy your AuthToken (Ex: 5eXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX) and replace the value `auth_token` in `CONFIG.ini`
 6. Finally for configuring variables, change `from_` in `CONFIG.ini` to your Twilio number.
 6. On the Twilio Site, go to **Numbers** (Main Black bar on Twilio site)
 7. Click your # > Scroll Down to `SMS & MMS`
 8. Replace Request URL with your NGROK value (Ex: http://941f0664.ngrok.io)