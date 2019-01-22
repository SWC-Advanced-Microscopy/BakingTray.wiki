# Upgrading ScanImage

* Quit ScanImage
* Unpack ScanImage into a new directory. For example, your current install may be at `C:\MATLAB\SI_R50` and you unpack the new version in `C:\MATLAB\SI_R51`
* Copy your machine data file into the new directory. Usually you can just use the same file.
* Rename your old install directory to something else (e.g. `C:\MATLAB\SI_R50_OLD`).
* Make a backup copy of this old install somewhere else (e.g. a remote server) in case you need to revert to it.

## VERIFY FOLLOWING!
* Add the new ScanImage directory to your MATLAB path. Remove the old one. Start ScanImage.
* Copy `.cfg` to the new install location. Load it then press save. 
* Copy your `.usr` to the new install location. Load it then press save. 
* Save the `.cfg`

HOW TO ALSO COPY MAPPING OF GALVO AND RESO?
