### Insert the sample
The sample is loaded into the microscope in a water bath. 
The blade is affixed to the blade holder (we use a new blade every 200 to 300 sections). 

### Open the prepare GUI

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/prepareSample/11_open_prepare_gui.jpg" />

Hit the "Prepare Sample" button on the main view.


### Set the blade position

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/prepareSample/13_set_blade_pos.jpg" />

Move the sample using the arrow buttons or the X/Y/Z edit boxes. 
You can change the step sizes from the default values using the edit boxes next to the arrow buttons.
You can also use WASD for X/Y and QE for Z if the Prepare GUI has focus. 
Hold shift for large motions. 
You should position the sample such that it's about a mm to the left of the blade and the blade tip is near the top of the sample in Z.
The hit "Set blade position". 
BakingTray now knows where the blade is with respect to the sample. 
You can edit this position manually using the edit boxes (highlighted in yellow). 

### Take the first slice

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/prepareSample/14_hit_slice_once.jpg" />

Move the sample two or three mm away from the blade (the cutting cycle will not start if the block is at or beyond the cutting position). 
Hit the "Slice" button to take one section. 
The system will start cutting and the button will say "Slicing", as shown above. 
You may stop the procedure at any time by pressing "STOP SLICING". 
The slice is taken using the parameters highlighted in yellow.
The block will be moved upwards by the thickness value in the _Prepare GUI_ (not the main GUI) and cut at the speed listed in the Prepare GUI. 
It will cut for the distance listed in the main GUI. 
The reasons for this will become clear in the next steps. 

### Approach the imaging depth

Likely you will need to slice away some agar or maybe part of you sample before you reach a location where you want to start imaging. e.g. we slice through most of the cerebellum before starting. 
Here we ask the Prepare GUI to take 3 slices of 350 microns (0.35 mm) each by pressing the highlighed button. 
You can change how many slices it will take using the edit box and you can stop at any time with the "STOP SLICING" button. 

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/prepareSample/16_take_a_series_of_thick_slices.jpg" />

We stil aren't through the cerebellum.
We initially cut very slowly (0.25 mm/s) in case the first slice was accidently very thick. 
So now we begin cutting a little faster: 0.35 mm/s. 
Since this is the going to be the cutting speed used during acquisition, the speed text turns green:

<img src="https://raw.githubusercontent.com/wiki/BaselLaserMouse/BakingTray/images/prepareSample/17_gradually_approach_cutting_thickness_1.jpg" />

Note we are also taking thinner slices. 
We eventually want to take three slices at the same speed and thickness as that use during imaging (60 micron slices for this sample). 
It is important to take three slices using the final parameters because otherwise the surface height with respect to the blade and objective will be too variable for reliable imaging. 
