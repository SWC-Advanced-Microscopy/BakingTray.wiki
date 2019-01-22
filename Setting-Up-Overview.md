## Before you start

* You will need a [suitable PC](https://github.com/BaselLaserMouse/BakingTray/wiki/Hardware) and a functioning install of ScanImage 5. 
Testing has been done with the latest release of ScanImage 5.2 but BakingTray should also work with its premium equivalent and likely also with later versions.
* Linear scanners will work, but a resonant scanner is recommended for speed and because the system is better tested in resonant mode. 
Keep in mind that higher speed Cambridge resonant scanners have a smaller angular range and will produce images with more noticeable shot noise since the pixel dwell times are shorter. 
Nonetheless, a 12 kHz scanner works well with bright signals. 
* You will need a 3-axis stage built from [supported motion hardware](https://github.com/BaselLaserMouse/BakingTray/tree/master/code/components/motion).
You may use different hardware, as it straightforward to [write the control classes](https://github.com/BaselLaserMouse/BakingTray/wiki/Motion-Control-Classes), but [V-508](https://www.physikinstrumente.com/en/products/linear-stages-and-actuators/stages-with-linear-motors-friction-free-magnetic-direct-drive/v-508-pimag-precision-linear-stage-1200210/) or [V-551](https://www.physikinstrumente.com/en/products/linear-stages-and-actuators/stages-with-linear-motors-friction-free-magnetic-direct-drive/v-551-pimag-precision-linear-stage-1200204/) stages from PI are strongly recommended.
* The stages should be [aligned with the imaging plane](https://github.com/BaselLaserMouse/BakingTray/wiki/Basic-calibrating-procedures).
* If you wish to cut the sample after each tile-scan you will need to bolt a vibrotome next to the objective.
The procedure for doing this with a Leica unit is described by [Economo et al](https://elifesciences.org/articles/10566). Also see [Ragan et al](http://www.nature.com/nmeth/journal/v9/n3/abs/nmeth.1854.html?foxtrotcallback=true) for details on sample preparation. 

## Installing Drivers
* Install [MATLAB](https://www.mathworks.com/products/matlab.html). 
BakingTray was tested on 2016a and should work on later releases. 
* If using PI stages, install the PI drivers for the stages and follow the instructions for setting up the MATLAB PI interface.
If you need to install the SDK in order to compile the PI drivers, [you may find this link useful](http://ch.mathworks.com/matlabcentral/answers/101105-how-do-i-install-microsoft-windows-sdk-7-1).
The PI MATLAB code will need to be in your path. 
It should be located at `C:\Users\Public\PI\PI_MATLAB_Driver_GCS2` once installed. 

## Software installation
This proceeds in two steps: 1) Installation and set up of ScanImage. 2) Installation and set up of BakingTray. 


### Installation and configuration of ScanImage
* Install [ScanImage](http://scanimage.vidriotechnologies.com/). 
* Follow the instructions in "[Setting up ScanImage](https://github.com/BaselLaserMouse/BakingTray/wiki/Setting-up-ScanImage)" to correctly configure the scan settings. 
* It is important that you [accurately calibrate](https://github.com/BaselLaserMouse/BakingTray/wiki/Calibrating-the-number-of-microns-per-pixel-with-ScanImage) the number of microns per pixel in ScanImage.
BakingTray uses this number to figure out where to move the stages. 
Also note the optional [fine-tuning](https://github.com/BaselLaserMouse/BakingTray/wiki/Fine-tuning-positioning-accuracy) procedure.
* You should now [De-noise and check the bias on your amplifiers](https://github.com/BaselLaserMouse/BakingTray/wiki/Adjusting-amplifier-noise-and-bias-in-ScanImage) since BakingTray disables the ScanImage offset correction. 

 
### Install and set up BakingTray
 * Clone BakingTray and add to you path `code`, `code/resources`, `code/components`, and the sub-directories in `code/components`. You can use the function at `BakingTray/addBTtopath.m` to do this.
* Follow the instructions in "[Starting BakingTray for the First Time](https://github.com/BaselLaserMouse/BakingTray/wiki/Starting-BakingTray-For-The-First-Time)".
* You will also want to familiarise yourself with the information on the [settings files](https://github.com/BaselLaserMouse/BakingTray/wiki/The-Settings-Files).
Pay particular attention to ensuring that the [stages can not be moved out of bounds](https://github.com/BaselLaserMouse/BakingTray/wiki/Setting-up-stages).

