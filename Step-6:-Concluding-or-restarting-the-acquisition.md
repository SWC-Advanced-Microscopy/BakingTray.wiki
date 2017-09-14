Once the requested number of sections have been acquired, the acquisition will stop automatically and the laser and PMTs will be switched off. 
Should you wish to stop the acquisition earlier, hit the "Stop" button in the acquire GUI. 
You will then be presented with a window asking you if you want to halt right now or at the end of the current section. 
After manually halting the acquisition, the PMTs are turned off but the laser **remains on**. 
If you wish to turn off the laser, enter the laser GUI and press "Turn Off".

### Restarting a stopped acquisition
It is possible to resume a stopped acquisition.
Resumption is still not well tested and there are some minor bugs, but in general it works.
Acquisition will resume from the section after the last completed section. 
Resumption part-way through a section is not yet supported.
Perform the following steps to resume an acquisition:
 
* Press the "Recipe" button in the main BakingTray window and load the recipe file in the acquisition directory you wish to resume. 
* You will be asked to confirm whether you wish  to resume the acquisition.
* Press "Yes" and check the parameters in the recipe and prepare GUI. 
* Then go to the Acquisition view and press "Bake".