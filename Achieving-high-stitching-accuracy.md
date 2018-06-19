# Achieving high stitching accuracy

Data will be stitched using [StitchIt](https://github.com/BaselLaserMouse/StitchIt). 
StitchIt assembles stitched sections out of individual tiles by placing images according to their position in the image grid and the number of microns per pixel of the images. 
If the number of microns per pixel is not accurate, the tile placement will also not be accurate.
Furthermore, StitchIt will assume images are undistorted and that the stage motions are perfectly in line with the scan axes. 
Deviations from the above will cause imperfections in stitching accuracy. 
These instructions explain how to create tweaked microns per pixel values and correct for any image distortion prior to stitching. 

It assumed that you have already:
* [Calibrated the number of microns per pixel](https://github.com/BaselLaserMouse/BakingTray/wiki/Calibrating-the-number-of-microns-per-pixel-with-ScanImage).
* [Aligned the scanners and stages correctly](https://github.com/BaselLaserMouse/BakingTray/wiki/Basic-calibrating-procedures) and you should already know if imaging a grid results in non-square grid lines.

You will need to install StitchIt before proceeding.

### Measuring and correcting for image distortion

Acquire a uniform EM grid. 
Part number 2145C from [2spi](www.2spi.com/category/grids) works well. 
This grid has a pitch of 25 microns, a hole width of 19 microns, and a bar width of 6 microns. 
Place the grid on a slide and seal with a coverslip and nail varnish. 
Image the grid at low power: the copper will auto-fluoresce under a 2-photon laser. 
Align the grid with the image axes. 
Use a higher image resolution (1 micron per pixel should do). 
This will make easiest to see any barrel or pincushion distortion. 
Inspect the image. 
If you see noticeable distortion then do the following:

1) Right click on the channel window and copy the image to the base workspace.
2) The `stitchit.tools.lensdistort` command to correct for the distortion. 
e.g. see what `imagesc(stitchit.tools.lensdistort(ImageData,0.2))` looks like. 
You will need to experiment and see the function help: note that `k` can be vector. 

Once you have settings that look reasonable to the eye, note down the values. 

Modify the scan settings file so it contains these numbers under a field called `lensDistort` e.g.

```
 setB:
  objective: nikon16x
  pixelsPerLine: 750
  linesPerFrame: 750
  zoomFactor: 1.0
  nominalMicronsPerPixel: 1.667
  fastMult: 1
  slowMult: 1
  objRes: 53.44
  lensDistort: {rows: 0, cols: 0.03}
```

You will likely need to repeat the measurements for different zoom values but not for different image resolutions. 