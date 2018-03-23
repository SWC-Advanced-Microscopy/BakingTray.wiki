
### Calibrating the number of microns per pixel
BakingTray uses the number of microns per pixel reported by ScanImage to determine where to move the stages. 
If this number is wrong you will get stitching problems. 
You will need to perform these steps when you first set up your system and also if you ever have to replace a scanner, since different scanners have slightly different gains. 
You may also need to repeat these steps for different versions of ScanImage. e.g. sometimes the scanner waveforms change slightly between releases. 

There are two procedures: one for "square" images, where the number of lines per frame and the number of pixels per line are the same. 
With square images it's pretty easy to just change the number pixels per line to change the resolution. 
Non-square images are discussed at the end.  


For square resonant images you do the following:

* In CONFIGURATION check "Pix=Lin" and "Square Pix"
* Copy the scan waveforms to an osciloscope with BNC cables and T-connectors
* Image EM grid (a copper grid will emit visible light when excited at low power with a 2p laser at most wavelengths. e.g. 850 nm will work)
* Orient your EM grid so that the grid axes run parallel to the imaging axes (it's OK to be a few degrees out)
* Set zoom to 1
* Choose 512 x 512 pixels

The goal is to obtain the largest FOV possible with the same number of microns per pixel along each axis. 
When you hit "Focus" you get an image and also you see the amplitude of the scan waveforms. 
You want a square image of the grid with the resonant mirror control signal at its maximum (probably +5V)
To achieve this:

* Run `hSI.hScan2D.plotFov2VoltageCurve` and try to generate a square-looking image by moving the control points up and down with buttons at the bottom right. 
* If you find you need a larger amplitude than the maximum resonant mirror control signal to generate a square-looking image then lower the FOV=1 point to, say, 4.5 then decrease the slow scan multiplier (MAIN CONTROLS) by a bit. Say, to 0.8. 
The other multiplier will change to 0.8 also. 
* Play with these parameters until the grid looks square at a zoom of 1 and a maximum resonant mirror control signal.
* Once this is done it should then be possible to zoom in and the grid remains square (or mostly square, you might need to add more control points on you graph). 
For our purposes, however, we won't be zooming in. 
We'll always want to be maximally zoomed out to allow the sample to be tiled with as few stage motions as possible. 
E.g. with our setup, scan multipliers of 0.75 yields near-square images with a 12 kHz scanner.

Once it looks approximately right, save the image and feed it to Grid2MicsPerPixel function in [measurePSF](https://github.com/raacampbell/measurePSF) to measure the exact number of microns per pixel along the rows and columns. 

ScanImage now needs to be told how many microns correspond to one optical degree of scan angle. 
You can see the current scan parameters in two ways.
One is to do it via BakingTray.
Start BakingTray after ScanImage and run:
```
>> hBT.scanner.returnScanSettings
```

If you haven't set up BakingTray you can try:
```
>> S=SIBT
>> S.returnScanSettings
```

Finally, you can access the values directly (but in a harder to read format) from the ScanImage API:

```
>> hSI.hRoiManager.imagingFovDeg
>> hSI.hRoiManager.imagingFovUm
```

Likely the reported image size will be different to that which you measured. 
This is because you need to tell ScanImage how the number of optical degrees relates to the number of microns at the sample. 
This is achieved by setting the property `hSI.objectiveResolution` which is the number of microns per degree of scan angle.
You can just do this at the command line and the value persists across sessions (no need to explicitly save it).
So you just do:
```
>> hSI.objectiveResolution = hBT.scanner.returnScanSettings.scannerMechanicalAnglePP_fast_axis / SIZE_OF_IMAGE_ALONG_COLS
```
You may now notice a problem: what if the number of microns per pixel down the rows is not the same?
There is only one number for linking scan angle to microns. 
Chances are that the number of degrees per volt isn't completely accurate for your scanners. 
The easiest way forward to change this scaling factor for the slow axis. 

Let's say we have 0.781 microns per pixel along the fast axis and 0.735 microns per pixel along the slow axis. 
This means that the slow axis is moving by less than we expect.
To start with we will change the V/optical degree value by:
```
new_value  = orig_value * (0.781/0.735)
```
Then re-image and check. 

### Hints:
* Leave the resonant scanner on the whole time so that it settles down. 
* Average 10 frames to improve SNR. 
* Right-click on the channel window and copy data to the base workspace to feed to the measurement function

After this process your slow axis microns per pixel will equal your fast axis microns per pixel. 
There is also a procedure for [fine tuning the stitching accuracy](https://github.com/BaselLaserMouse/BakingTray/wiki/Fine-tuning-positioning-accuracy).

### Setting up rectangular images
The FOV along the fast (X) resonant axis is likely smaller than that along the slow (galvo) axis. 
With an 8 kHz scanner the difference will be small, but with a 12 kHz scanner it will be large. 
In our system the fast axis has a range almost three times smaller than the slow axis. 
After setting up rectangular images we get 400 microns along the fast axis and 1100 microns along the slow axis. 
This greatly speeds up tile scanning because three times fewer stage motions are needed. 

To set up rectangular images that use the whole Y range:
* First perform the steps for square images because you want the number of volts per degree to be equal for two scan axes. 
* Now uncheck pix=line in the CONFIGURATION window. 
* Set the slow scan multiplier to a number that's as large as possible. 
On our setup this is about 1.9 to 2.1V (it may vary between ScanImage releases due to differences in the galvo waveform shape).
If you set this value to too large a number you'll get an error about the output buffer being empty.
* Press focus. Note that ScanImage automatically sets the number of lines so that the pixels remain square
* Image the grid and measure. 
You may need to take a small Z stack if not all of the grid is visible over the whole image. 
Alternatively manually average three or four depths at the command line with the right-click and export. 
* You should get the same number of microns per pixel as before.

You'll now have rectangular frames with a certain number of microns per pixel. 
You can go to "File > Save Configuration As" in ScanImage to allow you allow you to re-load this in the future. 
E.g. you could call your file "rectangle_078.cfg" for 0.78 micron/pixel images. 


### Creating a calibration lookup table for different image sizes
* The `hSI.objectiveResolution` va lue varies slightly (but significantly) between different image resolutions. 
* Some image resolutions produce square images for a given set of scan settings and others do not. Start at 512x512 pixels.

What to do about these things?
Repeat the above measurements for a range of image sizes and only work with image sizes that produce square pixels. 
You can automatically apply these settings by doing the following:

Make a `.csv` file that looks like this:
```
objective,pixelsperline,linesperframe,zoom,micronsperpixel,fastMult,slowMult,objres
nikon16x,256,683,1,1.933,0.75,2.0,59.6
nikon16x,300,800,1,1.322,0.75,2.0,58.75
nikon16x,400,1068,1,1.005,0.75,2.0,59.6
nikon16x,512,1365,1,0.785,0.75,2.0,59.55
nikon16x,800,2134,1,0.502,0.75,2.0,59.55
```

And place it in the `SETTINGS` folder and call it `scanImageFrameSizes.csv`.
All the above image sizes produce images that measure square with the EM grid measuring function. 
For instance, on our rig the 500 pixels per line setting did not measure square. 
So we do 512 pixels per line instead, as this did measure square. 
BakingTray will find this file and add these resolutions to the Scanner menu in the main view window. 
You can then select them and the settings will be applied. 
The method that does this is `hBT.scanner.setImageSize` (a method of `SIBT`), should you want to apply this at the command line. 
Alternatively, you can manually change settings in ScanImage. 
The `hSI.objectiveResolution` is not cached in the ScanImage `.cfg` file.

**NOTE**
Ensure that the number of scan lines is an even number or you will get a an illumination artifact that looks like this if you have Z stacks and change the laser power with depth:
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/illumProblemOddLines.jpg" />
What you are seeing is that the higher laser power for the optical plane below this one is happening one line earlier in each tile. 


### Fine adjustment
You can perform a [fine tuning](https://github.com/BaselLaserMouse/BakingTray/wiki/Fine-tuning-positioning-accuracy) of the number of microns per pixel using the [StitchIt](https://github.com/BaselLaserMouse/StitchIt)  chess-board stitching feature.