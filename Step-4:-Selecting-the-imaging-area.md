It's now time to find the surface of the sample and decide which area to image. 

### Open the laser shutter

The first job is to open the laser shutter.
Hit the "Open Shutter" button. 
Once opened, the button text will switch to "Close Shutter" and Shutter Open indicator will turn from red to green. 

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/20_open_the_laser_shutter.jpg" />

### Finding the sample surface
Prepare the rig for imaging: turn off the lights **then** turn on the PMTs, etc. 
Move the sample so the objective is over the middle of it and hit "Focus" in ScanImage.
In this case the objective is on a motorized stage and can be controlled using both a hand-pad and ScanImage.
The easiest way of finding the sample surface is place the objective a little too close to the sample and move it away whilst imaging. 
The following image shows the very top of the sample surface.
The image looks noisy as we are using a relatively low laser power and imaging with a 12 kHz scanner. 
You should use a lower power at this stage, as you'll be dwelling at a single FOV for a while and don't want to burn the sample. 
The image quality will be improved later by turning up the laser power. 

<a href="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/21_find_sample_surface_and_zero.jpg">
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/21_find_sample_surface_and_zero_thumb.jpg" />
</a>

### Finding the correct imaging depth
Zero the Z position indicator and slice again.
You should find that the surface of the sample remains at around the same depth (+/- about 5 microns). 
If the depth varies by more than about 10 microns, cut again and re-measure. 
Note that the surface may not be flat in some regions. 
e.g. if you're cutting from the cerebellum to the bulb, then you should reference from the pons as this area is physically more stable than the cerebellar hemispheres (at least around the transition region between the cerebellum and cortex).
Usually the surface height stabilises within a 3 cuts.
Sometimes it takes longer and rarely it alternates in a way that suggests the system is alternating between thick and thin sections. 
If this happens, switch to cutting thicker sections.
If this is not an option, try cutting a couple of slightly thicker sections then switch back to your intended section thickness. 
Once the sample surface is stable, move the objective down to about 20 to 35 microns beneath the surface. 
This will be your first imaging depth.

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/23_move_objective_about_20microns_down.jpg" />

### Choosing an imaging area
BakingTray images a rectangular area of the size you selected in the recipe.
The rectangular area begins at the front/left coordinates defined in Prepare GUI. 
If your sample is not a brain, roughly position the objective at this location and hit the "Set front/left" button.
If your sample is a brain and you're imaging from cerebellum to the bulb, find the ventral midline (you may see the basilar artery if you're at the right point) and press "Set ventral midline".
This will automatically set the front/left position.
For this option to work, the ventral surface will need to need to be facing towards the right as you look at the sample standing in front of the microscope.

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/24_find_the_ventral_midline.jpg" />

### Confirming the area to image
Press the green "Start" button (*Preview* in newer versions) in the main BakingTray window. 
A new window, the Acquisition View, will appear.
Press the "Preview Scan" button on the right (Until [this bug](https://github.com/BaselLaserMouse/BakingTray/issues/62) is fixed, wait until the scanning starts before changing any GUI values in ScanImage).
This will image the area you selected at low resolution using only one optical plane so you can check if the sample is well positioned.

<a href="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/25_Press_start_then_hit_preview.jpg">
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/25_Press_start_then_hit_preview_thumb.jpg" />
</a>

**NOTE:** After the preview scan the resonant scanner (if present) will remain on (if it wasn't already on). 
This is to allow it to achieve a steady temperature and may reduce drift in the bidirectional phase delay. 

### The completed preview scan
The completed preview scan should look something like this:

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/26_completion_of_preview_scan.jpg" />

Don't worry about the tile artifacts, [those will be cleaned up during final image assembly](https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ExampleBrainSliceCorrected.jpg) by [StitchIt](https://github.com/BaselLaserMouse/StitchIt). 
The lateral edges of the cerebellum are dark. 
This happens because we're very close to the rostral end of the cerebellum and it's poorly held in place by the agar. 
The rest of brain won't look like this and neither would more caudal regions of the cerebellum. 
More careful fixation might prevent this issue.

### What if the sample is badly framed?
You likely now want to change the region of the sample being imaged. 
The easiest way to do this is to use the box-draw button (the small `B` to the left of the Preview button). 
Click this, drag a box around the sample then double-click and confirm on the dialog box. 
You can zoom in and out with the `+` and `-` buttons. 
In addition, once the preview scan is complete, the text on the top left of the Acquisition View will report the stage coordinates as the mouse is moved over the preview image. 
You can use these values directly to set a new front/left position in the Prepare GUI edit boxes for the front/left position.
If the area to be imaged needs to be a different size, you can also manually edit the area to image in the main view (use the tiles as a scale). 
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/26b_drawBox.jpg" />
 
When the sample is framed to your satisfaction, you can move on. 
Remember to take into account the changing size of the sample at later sections and also any tilt in the mounting of the sample that might cause it to appear to translate across the imaged field as cutting progresses.

### Next
[Step 5: Starting the acquisition](https://github.com/BaselLaserMouse/BakingTray/wiki/Step-5:-Starting-the-acquisition)