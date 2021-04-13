## Windows
* If you don't have it already download [Python](http://www.python.org).  
  **Be sure to select `Add Python X.X to PATH` alongside the default options during install.** 

*  [Download the latest version of the script](https://github.com/sirloinofbeef/PlexTraktSync/wiki/Download), and store it somewhere you have access to.  
   _E.g: `C:\PlexTrakySync`_

* Run `setup.bat` and follow the prompts.  

---

## Linux

Open a terminal / command prompt and follow these steps:

* If you don't have it already, download and install [Python](http://www.python.org):  
  `sudo apt-get update`  
  `sudo apt-get install python3`  

*  [Download the latest version of the script](https://github.com/sirloinofbeef/PlexTraktSync/wiki/Download), and store it somewhere you have access to:  
  `mkdir -p ~/scripts/`  
  `cd ~/scripts/`  
  `git clone https://github.com/sirloinofbeef/PlexTraktSync.git`  

* Create a virtual environment to isolate the script from your OS:  
  `python3 -m venv ~/scripts/PlexTraktSync/.venv`  

* Install the script dependancies:  
  `~/scripts/PlexTraktSync/.venv/bin/pip3 install -r requirements.txt`  

* Run the script to start the setup and sync process:  
  `~/scripts/PlexTraktSync/.venv/bin/python3 main.py`  

* A cronjob line can be used to run syncs at regular intervals (optional).  
This is done using the command `crontab -e`, then entering the desired variables:  
`0 */12 * * * cd ~/scripts/PlexTraktSync/ && ~/scripts/PlexTraktSync/.venv/bin/python3 ~/scripts/PlexTraktSync/main.py`  
This example would run the script every 12 hours.  
For help configuring your own crontab, try [Crontab Guru](https://crontab.guru/examples.html)

---

## MacOS

Open a terminal / command prompt and follow these steps:

* If you don't have it already, download and install [Python](http://www.python.org):  
  `sudo apt-get update`  
  `sudo apt-get install python3`  

*  [Download the latest version of the script](https://github.com/sirloinofbeef/PlexTraktSync/wiki/Download), and store it somewhere you have access to:  
  `mkdir -p ~/scripts/`  
  `cd ~/scripts/`  
  `git clone https://github.com/sirloinofbeef/PlexTraktSync.git`  

* Create a virtual environment to isolate the script from your OS:  
  `python3 -m venv ~/scripts/PlexTraktSync/.venv`  

* Install the script dependancies:  
  `~/scripts/PlexTraktSync/.venv/bin/pip3 install -r requirements.txt`  

* Run the script to start the setup and sync process:  
  `~/scripts/PlexTraktSync/.venv/bin/python3 main.py`  

* A cronjob line can be used to run syncs at regular intervals (optional).  
This is done using the command `crontab -e`, then entering the desired variables:  
`0 */12 * * * cd ~/scripts/PlexTraktSync/ && ~/scripts/PlexTraktSync/.venv/bin/python3 ~/scripts/PlexTraktSync/main.py`  
This example would run the script every 12 hours.  
For help configuring your own crontab, try [Crontab Guru](https://crontab.guru/examples.html)

---

## Adding multiple servers
As of v 1.4 the script can sequentially sync with up to 5 servers:
### Windows  
After the initial setup, run `setup.bat` again and select `Configure the script to work with multiple servers` when prompted.  
### Linux / MacOS   
* Open a terminal / command prompt and navigate to the `data` directory of the downloaded script.  
  This is done using the command `CD` followed by the path to the data directory.  
_E.g: `cd ~/PlexTraktSync/data`_
* Run the command `python3 add_server.py` and follow the prompts.

---

## Sync settings

Script options can be disabled/enabled by editing `config.json` in the `data` directory.  
The following options can be toggled by changing them to `true` or `false` using a text editor:

 - Downloading liked lists from Trakt and adding them to Plex _(disabled by default)_
 - Downloading your watchlist from Trakt and adding it to Plex _(disabled by default)_
 - Syncing the watched status between Plex and Trakt _(enabled by default)_
 - Syncing the collected status between Plex and Trakt _(disabled by default)_
 - Display progress information in terminal for Movies and / or Shows _(enabled by default)_

## Notes

 - The first execution of the script will take a long time (up to 12 hours).  
   After that movies, shows and Trakt lists are cached, so it should run quicker.  
   Large sections (such as TV Shows) will still take a significant time.

 - The PyTrakt API keys are not stored securely, so if you do not want to have
   a file containing those on your hard drive, you can not use this project.
