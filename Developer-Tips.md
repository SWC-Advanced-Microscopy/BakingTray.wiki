* To run the stages through a tile scan:
```
>> hBT.scanner.armScanner; 
>> hBT.runTileScan;
```

* Running in dummy mode on an office PC:
```
>> %If no BakingTray in the path, cd to the project path and run:
>> addBTtopath
>> BakingTray('dummyMode',true)
```