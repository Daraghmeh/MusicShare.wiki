###Easy Method: Virtualenv  *(Linux)*
> Note: Can be done on Windows/MAC OSX as well.
 
 1. Install virtualenv, either `sudo apt-get install python-virtualenv` or  `sudo pip install virtualenv`
 2. Run virtualenv with Python 3.X interpreter, `virtualenv -p python3 envname` Change envname to whatever you like, we will use `modules`
 3.  Now activate virtualenv, `source modules/bin/activate && python -V`
 4.  Now for the python modules Twilio and Flasks
 5. Twilio, `easy_install Twilio`
 6. Flask, `easy_install Flask`
 7. Finally run, *python server.py*