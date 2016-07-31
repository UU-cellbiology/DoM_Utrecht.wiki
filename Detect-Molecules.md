# Detect Particles

This is main analysis module detecting and fitting Gaussian shaped spots on image. It has following parameters:

![Detect Particles window](http://katpyxa.info/software/DoM/DoM_Detect_Particles.png)

Detection will be performed on all image, **unless some ROI is chosen**. In this case only particles within this ROI would be added to [[Results table]].

### Task
Specifies what kind of job plugin should perform:
* **Detect molecules (no fitting)** task will just detect particles on image, but it will not perform fitting of 2D Gaussian. So that [[Results table]] will not contain any information about fitting (SD, localization error, etc) only X,Y coordinates of particles and their position within stack. X,Y coordinated are calculated from centroids, so the accuracy is quite good.
* **Detect molecules and fit** is default option. It will first detect molecules, perform Gaussian fitting and provide results.
* **Fit detected molecules** assumes there is already [[Results table]] present with detections in a proper format. This option is handy if detection is performed in some other plugin (for example, [ComDet](https://github.com/ekatrukha/ComDet/wiki)) and only fitting is required.

### PSF standard deviation
Estimated standard deviation of Gaussian in X and Y of [Point Spread Function (PSF)](https://en.wikipedia.org/wiki/Point_spread_function) of your microscope. Note, that this value must be provided in pixels of original image. It does not have to be precise, it is used just as initial fitting parameter and to optimize detection. If you don't know its value, you can read "[[How to quickly estimate SD of PSF in ImageJ]]" page to figure it out.

### Pixel size
Physical dimension of one pixel in nanometers. Very important parameter, since all measurement are calculated using this scale. Check magnification/camera pixel size of your setup or use imaging of microscopic rulers to get this value.



