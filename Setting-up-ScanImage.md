You should create a suitable [USR](http://scanimage.vidriotechnologies.com/display/SI2016/CFG+and+USR+Files) file for the system. i.e. Set up the number of chanels you typically use and so on. 
Save the file and have ScanImage load it on startup. 

You should also make one ore more configuration files for the imaging parmeters you typically use.
You might make one for square tiles, one for rectangular tiles and so on. 
Make sure you set reasonable default values for the [Fast Z](http://scanimage.vidriotechnologies.com/display/SI2016/Fast+Z+Controls) controls. 
We find that a flyback time of about 35 ms and a lag of about 5 ms is suitable for most scenarios.
You [should test this](http://scanimage.vidriotechnologies.com/display/SI2016/FastZ+Tuning+Window) for your hardware and save these values in the configuration file. 
BakingTray will automatically enable Fast Z when it starts scanning and will use whatever flyback and lag settings are already there. 
