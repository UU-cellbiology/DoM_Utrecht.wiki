This page contains step-by-step description of [[Chromatic correction]]<sup>(read it first)</sup> calibration.

### Input calibration data

Before running this wizard, you'll need to prepare two separate images/stacks of the same field of view containing a set of sub-diffraction objects in two channels: one channel would be considered REFERENCE and the other one WARPED. For example, one is an image in GFP channel (green, REFERENCE) and the other mCherry (red, WARPED, to be registered).

For this purpose we usually use **photomask** (glass covered with non-transparent layer of silver) with small holes with regular spacing (from this [supplier](http://www.compugraphics-photomasks.com/), for example): 

![photomask_green](http://katpyxa.info/software/DoM/DoM_CC_photomask_green.png)
![photomask_red](http://katpyxa.info/software/DoM/DoM_CC_photomask_red.png)

Alternatively, one can use **multi-color [Tetraspeck beads](https://www.thermofisher.com/order/catalog/product/T7279)** or two-color single molecules or even some non-specific small bright dirt spots on the coverslip, as soon as they are visible in both channels. The input data should not necessarily be only one image per channel, it can be a stack (but frames between channels should correspond to the same field of view).  
If there is only one bead/subdiffraction spot in the field of view, the calibration data can be made by scanning stage in _X_ and _Y_ and making picture in both channels. The important thing is to cover a whole filed of view, so chromatic aberration can be properly mapped across whole area. Here is example of stack with beads using stage scan:

![beads_scan](http://katpyxa.info/software/DoM/DoM_CC_beads__scan.gif)

Just be sure that you cover the whole image area, for example, here is maximum intensity projection of these two beads scanning stacks. This image is mostly for verification, use original stacks for calibration!

![beads_max](http://katpyxa.info/software/DoM/DoM_CC_beads_MAX.png)

Once you have this data, open both images or stacks in ImageJ/FIJI and go to

_Analyse -> DoM vX.X.X -> Chromatic correction -> **Make chromatic calibration**_

### Chromatic calibration parameters

Following dialog should be displayed:  

![General parameters](http://katpyxa.info/software/DoM/DoM_CC_cal_gen_parameters.png)

First parameter "_Max distance between particle images in both channels_" defines, well, maximum distance (in pixels) between particle images (centers) in both channel. For each detected particle in REFERENCE channel the plugin will search for the closest detected particle in WARPED within a circle of this radius.

The value of "_SNR threshold filter_" allows to filter out dim particles (dirt, false detections, etc) used for calibration by providing threshold for particles' [SNR](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#snr). The brighter the particle, the better localization precision and the calibration. 
You can estimate threshold SNR value by first [detecting particles](https://github.com/ekatrukha/DoM_Utrecht/wiki/Detect-Molecules) on your images and checking [[Results table]], which ones to keep, which ones to ignore.

Remaining checkboxes define generation of additional information/images (described below) used for the calibration verification. It is strongly recommended to check them, explore the outcome and re-do calibration with adjusted parameters' values.

Click OK to proceed.

### Choose REFERENCE channel
The following window should appear:

![ref_channel](http://katpyxa.info/software/DoM/DoM_CC_ref_dialog.png)

First of all, this window is "non-blocking", i.e. allows you to operate ImageJ and while it just hangs in the background, waiting for its buttons to be clicked. So if you didn't load your calibration images yet, you can still do it easily now. 

What this dialog asks you to do is to make a REFERENCE image "active" or "currently chosen". You can do it by just clicking on the ImageJ window containing corresponding image/stack.

In addition, if there is a ROI selected in the "active" image, the plugin will automatically crop the image to this ROI for analysis. So if you want to use the whole image, make sure there is no selected ROI. 

This "ROI selection" feature is added for cases when you simultaneously project both channels on different areas of the same camera's chip using channel splitter (for example, [OptoSplit](https://www.cairn-research.co.uk/products/fluorescence-detection/image-splitters/)). As a result, just a single calibration stack/image file can be used as an input. It is convenient for _in vitro_ single molecule experiments (no need to split calibration data). Be aware, that in this case the origin of coordinates moves to the left top corner of the selected ROI (for each channel). Which means that for the later usage of Results Table/Image correction you would need to crop images to the same ROIs first, before detection.

Click OK and [[Detect Molecules]] dialog will appear. Adjust detection parameters (SD of PSF) for this specific channel (it is recommended to check "Mark detected particles" option for visual inspection) and click OK. The plugin will detect reference particles in REFERENCE channel.

### Choose WARPED channel

Another non-blocking dialog will appear, asking you now to make active window with WARPED image/stack:

![dialog_warped](http://katpyxa.info/software/DoM/DoM_CC_warp_dialog.png)

As in previous step, detection parameter window will appear and plugin will detect corresponding particles in WARPED channel.

### Final dialog
In the end, the plugin will generate a set of verification images/data and the last final dialog should appear:

![final_dialog](http://katpyxa.info/software/DoM/DoM_CC_final_dialog.png)

If you choose to **store** calibration, it will be preserved at the ImageJ registry and will become current active calibration. So whenever you will need to correct image/table, plugin will not ask you for the calibration, it will just use the one that is currently **stored** (and it can be only one that is stored). If you restart ImageJ/FIJI (as well as computer), this calibration will still be there.

Also you can **save** calibration as a text file for the future use. But before using it for image/table registration, you will need to [load it](https://github.com/ekatrukha/DoM_Utrecht/wiki/Chromatic-correction#load-chromatic-correction) to ImageJ registry first.

To help you decide, if the generated transformation is good enough to be stored or saved, a set of additional output can be generated.

### Additional output

Depending on what checkboxes are ticked at the initial [parameters dialog](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-chromatic-calibration/_edit#chromatic-calibration-parameters), the plugin will generate some images/tables for verification and quantification of color registration. To understand them, it is important to know that the performed registration happens in two steps:
* first, optimal rigid translation is performed on images (or on max intensity projections in case of stacks) using cross-correlation;
* second, smooth B-spline grid transformation is applied.   

Here is description of the generated data to help you decide on the quality of calibration.

### Show points used for calibration

If this option is selected (which is recommended), the plugin will generate a composite image with overlay that marks the final particles pairs (found in both channels) used as a reference for registration. If stacks are provided then maximum intensity images are shown at the background:

![points](http://katpyxa.info/software/DoM/DoM_CC_points_image.png)

In this image the REFERENCE channel will use green LUT and the WARPED channel will use red LUT. Pairs of "found in both channels" particles are marked in reference channel with circles that are connected by lines with their corresponding image in warped image (marked by crosses). Only particles higher then provided [SNR threshold](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-chromatic-calibration/_edit#chromatic-calibration-parameters) are considered (and displayed). 

If you see that some particle pairs are missing (that should be included), it is a good idea to run the whole calibration procedure again and try to:
1. Lower SNR threshold
2. Increase maximum distance for search
in the [parameters](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-chromatic-calibration/_edit#chromatic-calibration-parameters) section.  

Adjusting these parameters often can fix "wrong" linking of particle detections in different channels.   
But be aware, that lowering of SNR threshold will deteriorate registration precision. Which means that for a better final accuracy one can consider a new acquisition of calibration images/experimental data.  

Absence of detected pair at some areas or field of view will lead to poorer registration at these locations. 

### Show final distortion map

If this option is checked, the illustration of vector map of displacements should appear:

![vectormap](http://katpyxa.info/software/DoM/DoM_CC_vector_map.png)

It is generated purely for illustration. First of all, this is map of displacements **after** whole image rigid translation registration, which account for overall image shift in _X_ and _Y_. The length of arrows (vectors) is relative, i.e. it is not equal to real displacements (arrows are longer). Second, to get absolute values, one needs to refer/check option to display the following table:

### Provide reference points coordinates in Results

If this option is checked, following Results table is generated:
![results_table](http://katpyxa.info/software/DoM/DoM_CC_results_table.png)

Here is description of columns (everything is in nm):
* (1-2) _X_ and _Y_ coordinates of points in REFERENCE channel
* (3-4) _X_ and _Y_ coordinates of corresponding points in WARPED channel (before registration)
* (5-6) _X_ and _Y_ coordinates of corresponding points in WARPED channel after rigid translation
* (7-8) _X_ and _Y_ coordinates of corresponding points in WARPED channel after rigid translation and B-spline grid transform
* (9) distance between points (1-2) and (3-4)
* (10) distance between points (1-2) and (5-6)
* (10) distance between points (1-2) and (7-8)

in addition, the plugin outputs some results to Log window:

### Log window results

![log_window](http://katpyxa.info/software/DoM/DoM_CC_Log_Window.png)

As can be seen from this example, the plugin reports results of rigid translation registration (in pixels), number of particles used for calibration and their density. The higher the density, the more precise is the registration.
In addition, it reports results of iterative refinement of B-spline grid (it becomes x2 denser/more detailed at each step).

### Verification

As a very last step, it is recommended [to register](https://github.com/ekatrukha/DoM_Utrecht/wiki/Chromatic-correction#image-or-stack-correction) the WARPED image (or maximum projection of the stack) and compare it with the REFERENCE, to make visual confirmation of calibration quality.

***


If you have any feedback, question or suggestion (on how to improve this description), write me an email to katpyxa (at) gmail.com
