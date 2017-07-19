## USR and CFG files
You should create a suitable [USR](http://scanimage.vidriotechnologies.com/display/SI2016/CFG+and+USR+Files) file for the system. i.e. Set up the number of chanels you typically use and so on. 
Save the file and have ScanImage load it on startup. 

You should also make one ore more configuration files for the imaging parmeters you typically use.
You might make one for square tiles, one for rectangular tiles and so on. 
Make sure you set reasonable default values for the [Fast Z](http://scanimage.vidriotechnologies.com/display/SI2016/Fast+Z+Controls) controls. 
We find that a flyback time of about 35 ms and a lag of about 5 ms is suitable for most scenarios.
You [should test this](http://scanimage.vidriotechnologies.com/display/SI2016/FastZ+Tuning+Window) for your hardware and save these values in the configuration file. 
BakingTray will automatically enable Fast Z when it starts scanning and will use whatever flyback and lag settings are already there. 


## Choosing scan settings for linear scanners

Linear scanners are slow and driving them too hard has trade-offs with image quality. 
Here is how to determining scan settings and approximate imaging times:

Set up ScanImage as follows (PMTs and laser can be off):

1) Channels dialog: display chan 1, check save boxes for largest 
number of channels you anticipate using. 
2) Set up saving into a junk directory. 
3) Set up the fast z controls (if you use this):
step, check enable, set up your typical number of optical sections and distance between sections. 
4) In MAIN CONTROLS: set "acqs" to acquire 10 to acquisitions
5) In User functions add `BT_timer` (which will need to be in you path) to 
'acqModeStart', 'frameAcquired', and 'acqDone', 'acqMode'
6) The pixels/line affects microns per pixel. Set zoom to 1 and makes sure Pix=Lin is checked in CONFIGURATION. 
Suggested pixels per line: between 500 and 1024. 
At larger numbers (will depend on your PC), you will get faster performance if you also disable viewing of chan1 
7) Set the pixel bin factor and sampling rate to get a line period of around 750 to 900 microseconds. 
You can go as low as 650, but that's not recomended. 
The image quality will get better above 800 microseconds, since the bidi scan artefacts are largely gone here. 
8) Now hit loop.

It then reports reasonable acquisition times:
e.g. 
For 11x15 tiles of 5x10 microns in 220 physical sections

Our setup yeilds the following times:
* 41 hours - 892 microsecond scan lines, 0.98 mics/pix, 2.0 MHz
* 33 hours - 716 microsecond scan lines, 0.98 mics/pix, 2.5 MHz
* 33 hours - 716 microsecond scan lines, 0.98 mics/pix, 2.5 MHz (NO CHAN 1 DISPLAY)
* 49 hours - 856 microsecond scan lines, 0.77 mics/pix, 4.0 MHz
* 106 hours - 834 microsecond scan lines, 0.52 mics/pix, 2.0 MHz (with chan1 display)
* 77 hours - 834 microsecond scan lines, 0.52 mics/pix, 2.0 MHz (WITHOUT chan1 display)

Now repeat but with 3x10 microns and 370 physical sections
* 35 hours - 716 microsecond scan lines, 0.98 mics/pix, 2.5 MHz


