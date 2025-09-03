Astrofiler is a tool to manage FITS files (currently, XISF files and other non-FITS images are coming in the next version!) 

Main features are as follows:

1. Load files from an incoming folder to a structured repository. For example if you had FITS files scattered across your D:\ drive you might set the Source Path in the Config Option to D:\ and let Astrofiler explore the entire drive and copy all files to the repository you set up in Config. This might be an external drive, network attached storage, etc.

2. Sync files - if you think the repository might have gotten out of sync or you loaded files manually, you can Sync Repo to clear the database and load it again from the FITS headers already in your Repository

3. Mappings - if you have a FITS header card (eg OBSERVER) that you want to default when imported or update all files in the Repo, the Imagers/Field Mappings option will let you set defaults (Set current to blank and replace with the default) or mass replacements (say TELESCOP is "Celestron C8 2032 F\10" and you want it to be "Celestron C8" just set up a mapping and as files are imported the header will be set correctly.

4. Downloads from Smart Telescopes - If you have a SeeStar or Dwarf, Astrofiler can download FITS images directly from the telescope. JPG and stacked FITS images are currently not downloaded (next version) but if you reprocess your Smart telescope images this is a great way to keep track of things!

5. Session Management - you may have 1000 images that make up one final image, comprised of lights, darks, flats, and bias frames. Using View / Sessions, you can link all of these files together into a Session and download it as one unit from the repo in a Siril format for processing. It's a great way to find those calibration frames you took last week!

To Get Started:

1. Download and install Astrofiler on your Windows PC, Mac, or Linux PC as per the instructions on the Github page
2. *VERY IMPORTANT* Tools / Configuration to set your Source Path and Repository Path. You can give Astrofiler permission to Save Modified Headers so if the FITS headers need to be updated it will do so. Also set your external FITS viewer here (I use ASIFitsView from ASIStudio, works great!) Remember to Save Settings!
3. If you want to do any mappings go to Images / Field Mappings to set FITS header defaults. Remember to click on Update FITS Headers on disk or the next time you Sync your repo the changes will be undone!
4. Go to Images / Load from Incoming to load all of the FITS files that can be found. View / Images to see them.
5. Go to Tools / Sessions to build the sessions from your data using the Regenerate button. You can do this anytime and it'll rebuild the sessions from scratch, if you've loaded new data or changed something manually
6. Check your Repo for Duplicates using View / Duplicates. You might want to Sync Repo first if you've made changes since this function works off the current database.

Now you have your repo all set up! TO check out a session go to View Sessions and right click on a session to check out the lights, darks, flats, biases etc. for your session.

Any questions just ask!
