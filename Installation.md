## Windows
* If you don't have it already, install Python - http://www.python.org  
   * During install select the **_Add Python X.X to PATH_** option alongside the default values. 

*  [Download the latest version of the script](https://github.com/sirloinofbeef/PlexTraktSync/wiki/Download), and store it somewhere you have access to.  
   _E.g: `C:\PlexTrakySync`_

* Run setup.bat and follow the prompts.  
   * Run it as normal, NOT elevated to Administrator.

---

## Linux / MacOS

Use the files in the data folder to complete the following steps:

* If you don't have it already, install Python - http://www.python.org  

*  [Download the latest version of the script](https://github.com/sirloinofbeef/PlexTraktSync/wiki/Download), and store it somewhere you have access to.

* Open a terminal / command prompt and navigate to the `data` directory of the downloaded script using the command `CD` followed by the path to the data directory.   
_E.g: `cd ~/PlexTraktSync/data`_

* Run `pip3 install -r requirements.txt` to install the required Python packages.

* To connect to Trakt you need to create a new API app: Visit [https://trakt.tv/oauth/applications/new](https://trakt.tv/oauth/applications/new), give it a meaningful name _(E.g: `Hawke.one`)_  and enter `urn:ietf:wg:oauth:2.0:oob`as the redirect url. You can leave Javascript origins and the checkboxes blank.

* Run `python3 sync_servers.py`.

* At first run, you will be asked to setup Trakt and Plex access. Follow the instructions, your credentials and API keys will be stored in `.env` and `.pytrakt.json` files. You can take a look at the progress in the `last_update.log` file which will be created. 

* A cronjob line can be used to run this script at set intervals. This is done using the command `crontab -e`, then entering the desired variables.  
_E.g: `0 */12 * * * cd ~/path/to/PlexTraktSync/ && ./data/plex_trakt_sync.sh` would run this script every 12 hours._

---

## Adding multiple servers
As of v 1.4 the script can sequentially sync with up to 5 servers:
### Windows  
After the initial setup, run setup.bat again and select the `Add a new server configuration` option when prompted.  
### Linux / MacOS   
* Open a terminal / command prompt and navigate to the `data` directory of the downloaded script using the command `CD` followed by the path to the data directory.  
_E.g: `cd ~/PlexTraktSync/data`_
* Run the command `py add_server.py` and follow the prompts.

---

## Sync settings

To disable parts of the functionality of this software, look no further than
`config.json`. Here, in the sync section, you can enable / disable the following things
by setting them to `true` or `false` in a text editor:

 - Downloading liked lists from Trakt and adding them to Plex _(disabled by default)_
 - Downloading your watchlist from Trakt and adding it to Plex _(disabled by default)_
 - Syncing the watched status between Plex and Trakt _(enabled by default)_
 - Syncing the collected status between Plex and Trakt _(disabled by default)_
 - Display log information in terminal for Movies and / or Shows _(enabled by default)_

## Notes

 - The first execution of the script will take a long time (up to 12 hours). 
   After that, movie details and Trakt lists are cached, so it should run 
   quicker. Large sections (such as TV Shows) will still take a significant time.

 - The PyTrakt API keys are not stored securely, so if you do not want to have
   a file containing those on your hard drive, you can not use this project.
