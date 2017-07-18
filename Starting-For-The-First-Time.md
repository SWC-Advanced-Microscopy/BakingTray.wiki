### Before you start

* You will need a functioning install of ScanImage 5. 
Testing has been done with the latest release of ScanImage 5.2 but BakingTray should also work with its premium equivalent. 
* You will need [supported motion hardware](https://github.com/BaselLaserMouse/BakingTray/tree/master/code/components/motion) or you will have to write your own control classes based on those that already exist. 
* By default, without a vibratome on the rig, BakingTray will just do time-lapse serial tile-scans. If you wish to cut the sample after each tile-scan you will need to bolt a vibrotome next to the objective. 
* Add to your path: `code`, `resources`, and `components` plus its sub-directories. 


### Starting BakingTray for the first time
* At the command line run `BakingTray`
* You will be prompted to [edit the system settings file](https://github.com/BaselLaserMouse/BakingTray/wiki/The-Settings-Files).
* The system will then create a file called `componentSettings.m`, which defines the properties of the hardware components the system is running with. Currently there is no "nice" way to edit this. BakingTray will fail to start at this point. You should go back, edit the `componentSettings` file and run `BakingTray` again. There are instructions in the file describing how it should be edited. 
* Also in the settings directory is a file called `default_recipe.yml`. The recipe files define the properties of an acquisition. When you start BakingTray, `default_recipe.yml` is read. You may edit this file so BakingTray starts with different defaults. You may create multiple such files and manually load one after BakingTray starts. e.g. different recipes for different organ types. 