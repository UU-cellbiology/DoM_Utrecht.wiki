This page contains step-by-step description of [[Chromatic correction]] calibration creation.

### Input data

Before running wizard, you need to prepare two separate images/stacks of the same field of view containing a set of sub-diffraction objects in two channels: one is considered REFERENCE and another one WARPED. For example, one is an image in GFP channel (green, REFERENCE) and another mCherry (red, WARPED, to be registered).

For this purpose we usually use **photomask** (glass covered with non-transparent layer of silver) with small holes with regular spacing (from this [supplier](http://www.compugraphics-photomasks.com/), for example): 

![photomask_green](http://katpyxa.info/software/DoM/DoM_CC_photomask_green.png)
![photomask_red](http://katpyxa.info/software/DoM/DoM_CC_photomask_red.png)

Alternatively, one can use **multi-color [Tetraspeck beads](https://www.thermofisher.com/order/catalog/product/T7279)** or two-color single molecules or even some non-specific small bright dirt spots on the coverslip, as soon as it is visible in both channels. Input data can be not only one image, but a stack (frame numbers should correspond to each other).  
If there is only one bead/subdiffraction spot in the field of view, calibration data can be made by scanning stage in _X_ and _Y_ and making picture in both channels. The important thing is to cover a whole filed of view, so chromatic aberration can be properly mapped. Here is example of stack with beads using stage scan:

![beads_scan](http://katpyxa.info/software/DoM/DoM_CC_beads__scan.gif)

Just be sure that you cover the whole image area, for example, here is maximum intensity projection of these two beads scanning stacks. This image is mostly for verification, use original stacks for calibration!

![beads_max](http://katpyxa.info/software/DoM/DoM_CC_beads_MAX.png)

Once you have this data, open both images or stacks in ImageJ/FIJI and go to

_Analyse -> DoM vX.X.X -> Chromatic correction -> **Make chromatic calibration**_

### Chromatic calibration parameters

Following dialog should be displayed:  

![General parameters](http://katpyxa.info/software/DoM/DoM_CC_cal_gen_parameters.png)

First parameter "_Max distance between particle images in both channels_" defines, well, maximum distance (in pixels) between particle image in both channel. For each detected particle in REFERENCE channel the plugin will search for the closest detected particle in WARPED within a circle of this radius.

The value of "_SNR threshold filter_" allows to filter out dim particles (dirt, false detections, etc) used for calibration by providing threshold for particles' [SNR](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#snr).  
You can estimate its value by first [detecting particles](https://github.com/ekatrukha/DoM_Utrecht/wiki/Detect-Molecules) on your images and checking [[Results table]], which one to keep, which one to ignore.

Remaining checkboxes regulate generation of additional information/images (described below) used for the calibration verification and it is strongly recommended to keep them on.

