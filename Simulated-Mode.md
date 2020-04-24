BakingTray has a simulated or "dummy" mode which allows it to run on any OS with no hardware connected. 
Not all features are supported. 
The simulated mode was initially used only to assist in basic GUI development. 
More recently (April 2020) it was extended to allow preview and baking by loading correctly formatted and downsampled past data.
There are some restrictions still: it's only been tested with one optical plane and channel.
Nonetheless, quite a lot is possible and simulated mode can easily be extended to encompass more features.

## Starting
```
BakingTray('dummyMode',true) % Start simulated mode

% Load and attach a preview stack:
load('/Path/To/Stack/CA_123_ApreviewStack.mat')
hBT.scanner.attachPreviewStack(pStack) % Attach it to the scanner
```

For details on the preview stack format see: https://github.com/raacampbell/autofinder


## Interacting with the dummy scanner
The main window has a "Scanner" menu. 
Go there and select "Open dummy scanner": a new window opens. 
Here you can select "Scanner > Acquire Tile" to see the current physical section (top) and the current tile (bottom). 
The position of the virtual stage in the stack is indicated by the red cross. 

You can open the Prepare GUI (at the command line: `hBTview.previewSample`), edit the stage position and acquire a new tile.
You can select "Scanner > Start Focus" to pan around the sample with the on-screen arrows or WASD whilst seeing the current tile update. 
When you are finished you can "Scanner > Stop Focus". 


