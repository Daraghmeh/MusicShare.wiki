Like with everything there is a certain process that is followed in order to achieve a goal. The goal with MusicShare is to have a text message perform commands on a Bose SoundTouch enabled device.

####Step 1: Bose SoundTouch API/Media Cotent API
 
 - Research API structure
 - Create new functions for the needs of MusicShare
 
####Step 2: NGROK
 
 - Creates the tunnel path needed from the localhost Bose Speaker IP to a Public IP Address in order for Twilio to send data back to the Python server.
 
####Step 3: Server Side (Flask)
 
 - Convert Twilio "text messages" to readable API calls for Bose Speaker.
 - Command Center ~ Controlling user's texts message in a queuing sort.
   method
 
####Step 4: Twilio
 
 - Allow users to send SMS to phone number in order to relay message to Server side.