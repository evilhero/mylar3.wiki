## Requirements
- At least Python version 3.7.5 - most heavily tested with 3.8.1 (2.x is not supported)
- Unrar is required to be on the system for ComicTagger integration to work (or RaR will work as well on Windows systems). If Unrar/RaR is not in the system path, the full path to the binary must be specified in the rar_exe_path field in .ComicTagger/settings located in either the root of Mylar or the user's home directory.
- ComicVine API key (found [here](https://comicvine.gamespot.com/api/) - program will have limited to no functionality without it

## Installation
- run `pip3 install -r requirements.txt` to install all required dependencies not included. 
- Note Windows users may need to run `py -m pip install -r requirements.txt` if the above fails.
- Prefer Docker? Take a look over [here](https://docs.linuxserver.io/images/docker-mylar3)! 
