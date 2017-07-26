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