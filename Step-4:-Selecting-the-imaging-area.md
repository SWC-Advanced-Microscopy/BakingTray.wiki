It's now time to find the surface of the sample and decide which area to image. 

### Open the laser shutter

The first job is to open the laser shutter:

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/20_open_the_laser_shutter.jpg" />

### Finding the sample surface

Move the sample so the objective is over the middle of it and hit "Focus" in ScanImage.
In this case the objective is on a motorized stage and can be controlled using both a hand-pad and ScanImage.
The easiest way of finding the sample surface is place the objective a little too close to the sample and move it away whilst imaging. 
The following image shows the very top of the sample surface.
The image looks noisy as we are using a relatively low laser power and imaging with a 12 kHz scanner. 
The image quality will be improved later. 

<a href="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/21_find_sample_surface_and_zero.jpg">
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/21_find_sample_surface_and_zero_thumb.jpg" />
</a>

### Finding the correct imaging depth
Zero the Z position indicator and slice again.
You should find that the surface of the sample remains at around the same depth (+/- about 5 microns). 
If the depth varies by more than about 10 microns, cut again and re-measure. 
Usually the surface height stabilises within a 3 cuts.
Sometimes it takes longer and rarely it alternates in a way that suggests the system is alternating between thick and thin sections. 
If this happens, switch to cutting thicker sections.
If this is not an option, try cutting a couple of slighly thicker sections then switch back to your intended section thickness. 
Once the sample surface is stable, move the objective down about 20 microns beneath the surface. 
This will be your first imaging depth.
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/23_move_objective_about_20microns_down.jpg" />

### Choosing an imaging area
BakingTray images a rectangular area of the size you selected in the recipe.
The rectangular area begins at the front/left coordinates defined in Prepare GUI. 
If your sample is not a brain, roughly position the objective at this location and hit the "Set front/left" button.
If your sample is a brain and you're imaging from cerebellum to the bulb, find the ventral midline (you may see the basilar artery if you're at the right point) and press "Set ventral midline".
This will automatically set the front/left position.

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/24_find_the_ventral_midline.jpg" />

### Confirming the area to image
Press the green "Start" button in the main BakingTray window. 
You might get a warning message at this point if you missed a setup step. 
A new window, the Acquisition View, will appear.
Press the "Preview Scan" button on the right. 
This will image the area you selected at low resolution using only one optical plane so you can check if the sample is well positioned.
<a href="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/25_Press_start_then_hit_preview.jpg">
<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/25_Press_start_then_hit_preview_thumb.jpg" />
</a>
        
        
  
 

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/ObtainingAPreviewImage/26_completion_of_preview_scan.jpg" />
