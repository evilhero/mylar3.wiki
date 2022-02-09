## Requirements
- At least Python version 3.7.5, preferably 3.8.1+ - most heavily tested with 3.9.4 (2.x is not supported)
- Unrar (linux/MacOS) or winRaR (windows) are required for ComicTagger integration to work. If Unrar/winRaR is not in the system path, the full path to the binary must be specified in the `rar_exe_path` field in **.ComicTagger/settings** located in either the root of Mylar or the user's home directory.
- ComicVine API key (found [here](https://comicvine.gamespot.com/api/)) - program will have limited to no functionality without it

## Installation
- from the root of the mylar installation (the location where you installed Mylar to), run the following command `pip3 install -r requirements.txt` to install all required dependencies not included. 
- Note Windows users may need to run `py -m pip install -r requirements.txt` if the above fails.
- Prefer Docker? Take a look over [here](https://docs.linuxserver.io/images/docker-mylar3)! 

## How to start Mylar
Depending on your version of python, and how many different versions you have installed on your machine - executing the python command itself may be different than normal. 

Typically this is either ``python`` or ``python3`` - however in some cases, ``python3.9`` or ``python39`` may also work (as an example if you had python3.9 installed, other versions you would just change out the 3.9/39 for that version). Note that this will normally coincide with the pip command above - _python3 = pip3_, _python3.9 = pip3.9_, _python = pip_, etc

From a command prompt/shell, and from within the Mylar program directory - type in ``<python executable> Mylar.py`` where _python executable_ is ``python``, ``python3``,etc as previously mentioned above

## Basic Usage
When Mylar is first started, it generates a config.ini, a mylar.db and will listen on the local interface only. Here are the 2 most common setups:

- Mylar is on same machine as the browser you're going to use:
    - Browse to ``http://localhost:8090`` / ``http://127.0.0.1:8090``
- Mylar is on a different machine than the browser you're going to use:
    - Start Mylar up, then shut it down (so that the config.ini is generated).
    - edit the config.ini (located in the main directory of the mylar installation).
    - locate the field ``http_host`` under the [Interface] heading within the config.ini
    - set the value to either ``0.0.0.0`` if you want Mylar to listen to all interfaces (including external), or the local IP address if you want any other local network devices to have access.
    - save the config, close it down. Then start up Mylar as per normal usage.
    - Browse to ``http://<mylar machine IP>:8090``
    - Note that if you are allowing Mylar to have external access (0.0.0.0), you should set a username/password within the configuration of Mylar to help ensure that no unauthorised access will take place.

## It's running - now what?
The 2 most important things you need prior to doing anything:
- add your ComicVine API Key
- set your Comic Location path

Both are set via the gears icon (configuration settings) located in the upper right of the page. 

Set the **ComicVine (CV) API Key** on the _2nd_ tab of the _Configuration page_ (Web Interface). Make sure that there are no spaces at the beginning and end, as well as removing the word None if it's present prior to entering the key. Without the CV API Key, Mylar cannot search/add/update series, so it's kind of important.

Just beneath that is the **Comic Location** field. This is the location where you want Mylar to start storing comics (ie. the root) - when adding series, post-processing issues, metatagging, renaming, etc this location is where Mylar will both look and send files (unless changed). Directories will be created beneath the path specified, in the format that is specified (this is called Folder Format and is on the Advanced Settings tab of the Configuration).

In order for Mylar to properly manage everything beneath this folder - it has to have complete access to the folder/sub-folders. In Linux terms, that's a ``7`` on the octet scale depending on if the user running mylar is the owner of the folder, or is part of the group. Windows permissions should be the typical ``+rwx``.

If you set your Comic Location path to a remote location (ie. not on the same physical machine as Mylar), even if it's within your internal LAN, you need to ensure that the **Enforce Permissions** option is Disabled (Configuration tab / Web Interface). While some users can enable this and not have any problems due to their mounting setup, the vast majority of users using remote mounts will encounter problems creating directories, moving files, etc if this is enabled. Disabling it just means that your OS will handle the permissions which are usually enforced from the parent directory.

