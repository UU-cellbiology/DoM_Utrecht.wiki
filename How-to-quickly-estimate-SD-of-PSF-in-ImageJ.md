In ImageJ open image containing sparsely distributed single molecules acquired on your microscopy setup, so you can see individual emitters. 

Make sure that you image does not have any scale, i.e. its width and height at the window title bar is displayed in pixels. If it has some physical units (um or nm), remove scale by _Analyze_ - > _Set Scale..._ -> _Click to Remove Scale_ -> _OK_.

Using [Straight Line Selection](https://imagej.nih.gov/ij/docs/guide/146-19.html#sub:Straight-Line-Selection) ROI tool draw a line across the spot of single emitter, approximately trying to cross pixel with maximum intensity:
 
![example image](http://katpyxa.info/software/DoM/DoM_SD_PSF1_image.png)

Proceed to _Analyze_ -> _Plot Profile_ (or just press Ctrl+K)

![plot profile](http://katpyxa.info/software/DoM/DoM_SD_PSF2_plotls.png)

In this window press _List_ button displaying intensity profile values:

![plot values](http://katpyxa.info/software/DoM/DoM_SD_PSF3_plot_values.png)

Select all values (Ctrl+A) in the list and copy them to clipboard (Ctrl+C). Proceed to _Analyze_ -> _Tools_ -> _Curve Fitting..._ and copy your values to this window, replacing existing one. Choose _Gaussian_ in the dropdown list of available fitting functions:

![fitter](http://katpyxa.info/software/DoM/DoM_SD_PSF4_fitter.png)

And press _Fit_ button. New window should appear displaying good fitting of Gaussian curve (blue) to your data points (red circles):

![fitting results](http://katpyxa.info/software/DoM/DoM_SD_PSF5_fitter.png)

If the fitting did not converge or looks bad, try repeating above steps using shorter or longer Line ROI.

The estimated SD of PSF parameter that is needed is **d** (in this specific example d=1.96219). You can use its value for (Detection settings)[https://github.com/ekatrukha/DoM_Utrecht/wiki/Detect-Molecules#psf-standard-deviation].

***

Ok, what about more precise estimation using DoM plugin?

f