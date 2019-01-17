### Confirming the beam intensity with z-depth
To quickly check how the images look at deeper depths, first confirm that the FAST Z CONTROLS window indicates the correct number of depths and spacing between depths.
The first time you open the BakingTray Acquisition View the current Z stack parameters are copied to ScanImage.
Now set Power/Depth Adjust in POWER CONTROLS. 
If you haven't done this before, try "Default Exponential" and a constant of about around 250 to 500:

<a href="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/StartBake/28_check_z-intensity_and_set_power_and_gain.jpg">
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/StartBake/28_check_z-intensity_and_set_power_and_gain_thumb.jpg" /></a>

Place the objecive over the middle of the sample then hit "Grab" in the main ScanImage window. 
You should see images of the sample at each depth and hopefully it will look similarly bright at each depth. 
You can increase the ramp of the power with depth by making the depth constant smaller. 
Once you have a good value, it can be reused for similar samples.
Likely no single value will be perfect. 
For example, in brains the signal is attenuated much faster with depth when imaging white matter compared to gray matter.


### Checking the bidirectional phase correction 
We will scan bidirectionally for speed. 
If you have not already done so, you should zoom into a region of the sample which contains obvious features and tweak the bidirectional scan phase value. 
Once done, you can save the configuration file and the value will be reused. 
It should need little or no tweaking across samples.

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/StartBake/29_optionally_check_bidi_phase_correction.jpg" />

At faster speeds with linear scanners (line periods shorter than about 800 us) the phase can vary across the scan line.
So either don't use very fast values, or switch to resonant scanning, or apply a correction post-hoc. 

### Checklist
* Is the bidi phase correction good?
* Did you select the desired channel to display (displaying more than one slows acquisition)
* Did you set the laser power and the ramping of power with depth?
* Is the flyback blanking as you need it to be?
* PMTs on, not set to "Auto On", correct gain for your sample

### Start!
Once you're done with the above, hit "Bake" in the Acquisition View. 

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/StartBake/30_hit_bake.jpg" />

You can now also pause the acquisition (which does not turn off the PMTs), stop it immediately or at the end of the current section. 

### Next
[Step 6: Concluding the acquisition](https://github.com/BaselLaserMouse/BakingTray/wiki/Step-6:-Concluding-or-restarting-the-acquisition)
