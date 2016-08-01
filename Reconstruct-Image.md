This module renders (reconstructs) detected localizations from [[Results table]] as a probability map. As a result, it generates 32-bit image where each molecule is represented as a [2D Gaussian](https://en.wikipedia.org/wiki/Gaussian_function#Two-dimensional_Gaussian_function) with integrated intensity of 1. Settings window looks like this:

![parameters window](http://katpyxa.info/software/DoM/DoM_Reconstruct_Image.png)

It has following parameters/comments:

### For reconstruction use

Whether to render all particles or only ["true positives"](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#false_positive).

### Average localizations precision in X and Y 

is calculated from [[Results table]] and shown here mostly to help with estimation of next parameter.

### Pixel size of reconstructed image

is in nanometers.

### Width and height of original image

define the area of the reconstructed image in original pixels. Usually they are just dimensions of original stack/image. These values are estimated using _max_([X_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_nm)) and _max_([Y_nm](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_px)) columns of [[Results table]] and can be overruled to expand/shrink reconstructed area.

### SD of spots

Standard deviations in X and Y of rendered Gaussian per spot. In case of **Localization precision** option the
values are picked up from [X_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_loc_errornm) and [Y_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_loc_errornm) columns. In case of **Constant value** renders symmetric Gaussian with SD specified by next parameter.

### Value of SD in case of constant

is in nanometers. It is used to render particles in case of **Constant value** of previous parameter.

### Cut-off for localization precision

if selected, renders only particles which have localization error in X _**and**_ Y smaller than the value of the next parameter.

### Cut particles off with localization precision less then

is in nanometers.

### Reconstruct with translation

shifts all rendered particles by provided values (in nanometers). It is handy for datasets with two-color/channels consecutive acquisitions, if there is drift of microscope's stage. When reconstructing the second channel, final values from [[Drift Correction]] table of the first channel can be provided.

### Use frame interval

if selected, renders only particles from provided range of frames.

### Average localizations in consecutive frames within 1 pixel

option is used to "bin" together multiple frames of photoactivation event for single fluorescent emitter. If selected, the plugin searches for detected positions of particles within one pixel of original image that span some continuous frame interval. Under assumption of sparsity they are treated as localizations of the same molecules. For these events plugin calculates and renders [weighted averages](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) of [X_(px)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_px), [Y_(px)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_px), [X_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_nm) and [Y_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_nm) using corresponding squared values of [X_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_loc_errornm) and [Y_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_loc_errornm) as weights. 

Rendered values of [X_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#x_loc_errornm) and [Y_loc_error(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#y_loc_errornm) are recalculated according to [propagation of error](https://en.wikipedia.org/wiki/Propagation_of_uncertainty) principle/formula.

The same happens with mean values and errors of [Z_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#z_nm), [Amplitude_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#amplitude_fit), [BGfit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#bgfit), [SD_X_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#sd_x_nm) and [SD_Y_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#sd_y_nm).

### Update Results table with average localizations

in case the previous parameter is checked, updates [[Results table]] with recalculated values (according to rules above). In addition, for the parameters [IntegratedInt](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#integratedint), [SNR](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#snr), [R2_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#r2_fit) and [Iterations_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#iterations_fit) just simple average is calculated. 

[Frame_Number](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#frame_number) is the last frame number of the photoactivation event and [False_positive](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#false_positive) is automatically set to "true positive" value (zero).