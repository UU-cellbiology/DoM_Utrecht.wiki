This page contains step-by-step description of [[Chromatic correction]] calibration creation.

### Input calibration data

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

The value of "_SNR threshold filter_" allows to filter out dim particles (dirt, false detections, etc) used for calibration by providing threshold for particles' [SNR](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#snr). The brighter the particle, the better localization precision and calibration. 
You can estimate its value by first [detecting particles](https://github.com/ekatrukha/DoM_Utrecht/wiki/Detect-Molecules) on your images and checking [[Results table]], which one to keep, which one to ignore.

Remaining checkboxes regulate generation of additional information/images (described below) used for the calibration verification and it is strongly recommended to keep them on.

Click OK to proceed.

### Choose REFERENCE channel
The following window should appear:

![ref_channel](http://katpyxa.info/software/DoM/DoM_CC_ref_dialog.png)

First of all, this window is "non-blocking", i.e. allows you to operate ImageJ and just hangs there, waiting its buttons to be clicked. So if you didn't load your calibration images yet, you can still do it now. 

What it asks you to do is to make REFERENCE image "active" or "currently chosen". You can do it by clicking on the window containing corresponding image/stack.

In addition, if there is ROI selected in the "active" image, for analysis, the plugin will automatically crop image to this ROI. If you want to use the whole image, make sure there is no selected ROI. 

This feature is added in case you simultaneously project both channels on the camera's chip using channel splitter (for example, [OptoSplit](https://www.cairn-research.co.uk/products/fluorescence-detection/image-splitters/)). Be aware, that in this case the origin of coordinates moves to left top corner of ROI. Which means that for Results Table/Image correction you would need to crop images to the same ROI first, before detection.

Click OK and [[Detect Molecules]] dialog will appear. Adjust detection parameters (SD of PSF) for this specific channel (it is recommended to check "Mark detected particles" option) and click OK. Plugin will detect reference particles in REFERENCE channel.

### Choose WARPED channel

Again, following non-blocking dialog will appear, asking you now to make active window with WARPED image/stack:

![dialog_warped](http://katpyxa.info/software/DoM/DoM_CC_warp_dialog.png)

As in previous step, detection parameter window will appear and plugin will detect corresponding particles in WARPED channel.

### Final dialog
In the end, plugin will generate a set of verification images/data and the last final dialog should appear:

![final_dialog](http://katpyxa.info/software/DoM/DoM_CC_final_dialog.png)

Output of calibration images will be described below (it depends on what checkboxes you chose at [parameters dialog](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-chromatic-calibration/_edit#chromatic-calibration-parameters)), but here is what's need to be decided.

If you choose to **store** calibration, it will be preserved at the ImageJ registry and will become current active calibration. So whenever you will need to correct image/table, plugin will not ask you for the calibration, it will just use the one that is currently **stored** (and it can be only one that is stored). If you restart ImageJ/FIJI (as well as computer), this calibration will still be there.

Also you can **save** calibration as a text file for the future use. But before using it for image/table registration, you will need to [load it](https://github.com/ekatrukha/DoM_Utrecht/wiki/Chromatic-correction#load-chromatic-correction) to ImageJ registry first.

### Additional output

Plugin generates some images/tables for verification and quantification of color registration. To understand them, it is important to realize, that the registration happens it two steps:
* first, rigid translation is performed on images (or on max intensity projections in case of stacks);
* second, smooth B-spline grid transform is applied.

### Show points used for calibration

If this option is selected, plugin will generate a composite image with overlay that marks points, used as a reference for registration:
[!points](http://katpyxa.info/software/DoM/DoM_CC_points_image.png)