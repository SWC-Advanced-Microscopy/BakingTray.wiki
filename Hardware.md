## Computer

Buy the fastest Intel-based computer you can. 
Prioritise CPU speed over number of cores, since ScanImage runs single threaded. 

We acquire images to a local RAID array: four platter drives in RAID 1+0. 
Unless you anticipate very large datasets, 2 TB or 4 TB drives should be sufficient.  
This should ideally be set up using the built-in motherboard RAID, to keep the slots free. 
Consult your motherboard manual and set the on-board SATA ports to RAID mode if necessary *before* installing Windows. 
Windows is stupid and fails to boot if you switch to RAID mode afterwards. 
In the event that you do need to switch SATA mode and Windows complains (it will likely BSOD) then you can try the following

1) Just boot it into safe mode and it should automatically install the RAID drivers. 
After booting into safe mode once it should then be able to boot normally.
If this fails, check whether the RAID drivers are installed (look on motherboard manufacturer' website and download the drivers) then try again. 


2) [http://www.askvg.com/how-to-change-sata-hard-disk-mode-from-ide-to-ahci-raid-in-bios-after-installing-windows](http://www.askvg.com/how-to-change-sata-hard-disk-mode-from-ide-to-ahci-raid-in-bios-after-installing-windows)


We are using the following hardware in our Windows 7 acquisition machine:

* i7-6700K @ 4 GHz, 16 GB DDR4-2133 MHz RAM, H170-Pro motherboard
* Data acquired to: Adaptec RAID 6405E, 4x 6 TB WD Black RAID 0+1 (motherboard RAID should also work and is preferable). 
* Image acquisition, Pockels control, PIFOC control: NI PXIe-1073, PXIe-6124 with NI 5734, 3x PXIe-6341
* PMT control: NI USB-6343 (overkill, but it was the easiest option)
* NVIDIA GeForce GT 730 to drive a pair of DELL U2715H monitors. Otherwise the on-board graphics are fine. 
* Oxford Semiconductor 4 port PCIe serial adaptor for PIFOC and motion control hardware (laser comms via motherboard serial port). 


### Installation
* Install [MATLAB](https://www.mathworks.com/products/matlab.html). 
BakingTray was tested on 2016a and should work on later releases. 
* Install [ScanImage](http://scanimage.vidriotechnologies.com/display/SIH/ScanImage+Home)
* If using PI stages, install the PI drivers for the stages and follow the instructions for setting up the MATLAB PI interface.
If you need to install the SDK in order to compile the PI drivers, [you may find this link useful](http://ch.mathworks.com/matlabcentral/answers/101105-how-do-i-install-microsoft-windows-sdk-7-1).