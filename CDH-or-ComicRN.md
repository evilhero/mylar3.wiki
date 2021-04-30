**Completed Download Handling (CDH) - Preferred**
- For the given download client (SABnzbd / NZBGet) simply click on the Enable Completed Download Handling option.
- For SABnzbd to work, you need to make sure you have a version > 0.8.0 (use the Test Connection button for verification)

**ComicRN**
- You need to enable the Mylar APIKey for this to work (_Configuration --> Web Interface --> API --> Enable API --> Generate --> Save Configuration_).
- Within the _post-processing/_ folder there are 2 files (**autoProcessComics.py** and **autoProcessComics.cfg.sample**)
- Within the _post-processing/_ folder there are 2 directories (**nzbget**, **sabnzbd**) and within each of these client folders is a **ComicRN.py** script that is to be used with the respective download client.
- Edit the autoProcessComics.cfg.sample file:
  - enter your Mylar ```host```, ```port```, ```apikey``` (generated from above), and ```ssl```(**0** for no, **1** for yes)
  - save the ```autoProcessComics.cfg.sample``` as ```autoProcessComics.cfg.```
- Copy **autoProcessComics.py**, **autoProcessComics.cfg** and the respective **ComicRN.py** into your SABnzbd/NZBGet scripts directory (or wherever your download client stores its scripts).
- Make sure SABnzbd/NZBGet is setup to have a 'comic-related' category that points it to the ComicRN.py script that was just moved. 
- Ensure in Mylar that the category is named exactly the same.