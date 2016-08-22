This module renders (reconstructs) detected localizations from [[Results table]] as a probability map. As a result, it generates 32-bit image where each molecule is represented as a [2D Gaussian](https://en.wikipedia.org/wiki/Gaussian_function#Two-dimensional_Gaussian_function) with integrated intensity of 1. Settings window looks like this:

![parameters window](http://katpyxa.info/software/DoM/DoM_Reconstruct_Image_v.1.1.1.png)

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

The weighted average procedure happens with mean values and errors of [Z_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#z_nm), [Amplitude_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#amplitude_fit), [BGfit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#bgfit), [SD_X_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#sd_x_nm), [SD_Y_(nm)](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#sd_y_nm).  
[Frame_Number](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#frame_number) and [False_positive](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#false_positive) are simply averaged and rounded.

### Update Results table with average localizations

in case the previous parameter is checked, updates [[Results table]] with recalculated values (according to rules above). In addition, for the parameters [IntegratedInt](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#integratedint), [SNR](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#snr), [R2_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#r2_fit) and [Iterations_fit](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#iterations_fit) just simple average is calculated. 

### 3D-reconstructions

if checked, renders image using particles [Z coordinates](https://github.com/ekatrukha/DoM_Utrecht/wiki/Results-table#z_nm) with options below.

### Render as Z-stack

Reconstructs image as a set of Z-slices with distance between them defined by parameter below. At the current moment (August 2016) it does not take into account error in Z localization, i.e. each particle is plotted only once in stack (i.e. it is not rendered as 3D Gaussian).

### Render as Colorcoded

In this case plugin renders image where Z coordinate is coded by color defined by [LUT, color look-up table](https://en.wikipedia.org/wiki/Colour_look-up_table). How exactly it is done? It picks LUT selected by parameter below and converts each color to [HSB space](https://en.wikipedia.org/wiki/HSL_and_HSV). In short, any color can be represented in RGB space by three numbers, i.e. "intensities" of red, green or blue components.  Alternatively, it can be represented by H=hue (kind of "wavelength), S="[saturation](https://en.wikipedia.org/wiki/Colorfulness)" and B=brightness (kind of "intensity"). Plugin renders Z coordinate information using hue and saturation, while rendered intensity (localization precision) is coded in brightness value. It is coded in two different ways, more precisely:

### Render as Colorcoded (added colors)
In this case if there are two overlapping particles at the same pixel, their intensity will be summed up in B(brightness) channels. Values of H(hue) and S(saturation) will be calculated as [weighted averages](https://en.wikipedia.org/wiki/Weighted_arithmetic_mean) with intensities as weights. This type of rendering represents bright "transparent" accumulating rendering, making structures with overlapping pixels brighter, in comparison to:

### Render as Colorcoded (max proj)
In this case if there are two overlapping particles at the same pixel, H(hue) and S(saturation) values are picked from the particle with highest intensity (so its values becomes final B(brightness)).

### Z-distance between slices
in nm, defines (well) distance between slices of rendered Z-stack in case of _Render as Z-stack method_ (see above.

### Calculate Z-values based on calibration
Convenient shortcut, so there is no need to click for and call [[Calculate Z values]]. Updated [[Results table]] with calculated Z coordinates.

### [[Scaled colorcode for depth]]
for explanation requires separate page (please click on title).

### LUT for colorcoded render
Color look-up table list loaded from [available LUTs](http://imagej.net/Color_Image_Processing#Pseudo-color) at your installation of ImageJ/FIJI.