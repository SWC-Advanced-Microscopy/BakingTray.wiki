BakingTray uses configuration files located in the `SETTINGS` directory.


### System Settings
The so-called "system settings" are those that describe parameters of the rig that are unlikely to change between sessions. 
This includes things like how fast the stages are supposed to move, the settling time of the PIFOC, and general features of the cutting cycle. 
`BakingTray.settings.readSystemSettings` parses `systemSettings.yml` and creates it if does not already exist.
