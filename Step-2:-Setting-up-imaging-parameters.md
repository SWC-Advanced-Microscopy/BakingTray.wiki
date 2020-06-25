

**THE DOCUMENTATION HAS MOVED** Please go to [http://bakingtray.mouse.vision](http://bakingtray.mouse.vision)



### Now is a good time to turn on the laser
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/05_power_on_laser.jpg" />

Hit the "Laser" button in the main view then press "Turn On" on the laser window. 
After hitting this button the text switches to "Turn Off", as shown above.
The power will increase slowly and eventually the modelock indicator will turn from red to green. 


### Select a directory to which data will be saved
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/06_select_save_directory.jpg" />

Hit the "Dir" button to select a directory where data will be saved.
**Do not use spaces in the directory name.** 
Your current working directory in MATLAB will be unchanged. 


### Edit the recipe
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/07_edit_the_recipe.jpg" />

The "recipe" describes the acquisition parameters, edit to your needs.
Here we have changed:
* The number of sections we will cut. Note how this changes the sampled "depth" to 7.2 mm. 
This is the number of sections multiplied by the thickness of each section.
The number of allowed sections is automatically capped based upon the current remaining travel range of the z-stage.
* The number of optical planes within each section has been changed to 4. 
There will be 4 equally spaced optical planes imaged within each physical section. 
The separation bewtween these is listed in the text above the recipe: 15 microns. 
* The area to be imaged is unchanged and this determines the number of tiles (as listed in the status text). 
We will decide _where_ to image next, when we tell the system where the sample is located. 
* We will be cutting 60 micron thick sections (0.06 mm) at a cutting speed of 0.35 mm/s and the blade will cut a linear distance of 18 mm. This should be enough for the blade to get through sample and proceed a little further over the other side so the cut section clears the sample block.
* It's also suggested that you change the sample ID. Above the default value is shown. 
* Note that it is possible to [image multiple brains at once](https://github.com/SainsburyWellcomeCentre/BakingTray/wiki/Imaging-multiple-brains-at-once).

### Select the image resolution
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/09_select_image_resolution.jpg" />

The resolution of the acquisition determines the number of microns per pixel.
You can change settings in ScanImage, but in order to maintain good calibration between the image size and the actual number of microns per pixel you should use the pop-up menu shown above. 
Instructions for setting up this menu item if it doesn't exist are [here](https://github.com/BaselLaserMouse/BakingTray/wiki/Calibrating-the-number-of-microns-per-pixel-with-ScanImage).

Once you have done this, you will see that the image size in ScanImage and Tile Size in BakingTray have updated:   
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/10_image_resolution_selected.jpg" />

---
### Advanced usage: non-standard image resolutions
The tile size and image resolution shown in the above status text and in ScanImage are the values that will be used during acquisition. 
If you set the tile size with the pop-up menu then subsequently modify it manually in ScanImage, the value in the pop-up menu is no longer relevant and will be ignored.
The label text "Tile Size" will turn red when this happens as a warning, although you may proceed with the acquisition. 
The label text will also turn red if the zoom setting in ScanImage is changed, since then the microns per pixel value in the pop-up menu is no longer correct. 

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/SettingUpParameters/10a_res_mismatch.jpg" />

BakingTray will honour the values you have chosen but you may well need to tweak stitching parameters _post-hoc_ to get nice stitching. 
It is, therefore, not recommended you over-ride the built-in pixel size options

---

### The ScanImage CHANNELS window
Select which channels are to be saved using the "Save" checkboxes in the [ScanImage Channels window](http://scanimage.vidriotechnologies.com/display/SI2019/Channels). 
Select which channels are to be displayed on-screen during acquisition using the "Display" checkboxes. 
These settings can not be changed once acquisition commences. 
If you selected multiple channels to display, all but one will be disabled after the first section is complete once the acquisition begins. 
This is done for performance reasons. 

### Next
[Step 3: Preparing the sample](https://github.com/BaselLaserMouse/BakingTray/wiki/Step-3:-Preparing-the-sample)