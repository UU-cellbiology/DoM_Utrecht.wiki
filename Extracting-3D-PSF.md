To [[Make Z calibration]], it is more reliable to use an averaged PSF z-stack, made from the individual PSF images. In principle, there are many solutions out there, for example [[1](https://gdsc-smlm.readthedocs.io/en/latest/model_plugins.html#psf-creator)] and [[2](https://gist.github.com/bnorthan/5f9f31292923b673014794116a4c7fd3)]. 

But here we will give a brief explanation on how to do this using [BigStitcher](https://imagej.net/plugins/bigstitcher/index) plugin for FIJI (you need to install it, of course). More details on [PSF extraction](https://imagej.net/plugins/bigstitcher/psf) can be found on the plugin webpage.

1) First, load a z-stack containing beads to FIJI and convert it to XML format: _Plugins->BigDataViewer->Export Current Image as XML/HDF5_
2) Start _Plugins->BigStitcher->BigStitcher_ and in the "Select dataset for Stitching Explorer" dialog choose saved converted XML file.
3) In the newly opened "Multiview Explorer" window right-click on the loaded dataset and choose "Detect Interest Points".
4) In the next dialog, choose a "_Difference-of-Gaussian_" detection and label name, for example, "beads".
5) In the next dialog, use "_3-dimensional quadratic fit_" for subpixel localization and "_Interactive_" value for "I_nterest point specification_". Also, choose "Downsample XY" and "Z" values as "1x". In the next window choose the loaded dataset, click "OK".
6) A new window should appear with the Z-stack and detection preview in the rectangular ROI (you can move it and change the current z-slice). Now you can adjust detection parameters: "**Sigma 1**", i.e. the size of beads and "**Threshold**", i.e. minimal brightness. Once you are happy with detection, click "Done" button.
7) To build averaged PSF, right-click again on the dataset in the "Multiview Explorer" and choose "_Point Spread Functions-> Extract.._"
8) Choose "beads" and "_Interest points_" and make sure to UNSELECT "_Use Corresponding interest points_" checkbox. Optionally you can select "_Remove min intensity projections from PSF_", but it can be done later. Choose the size of the crop around PSF in all dimensions and click "OK".
9) Now a checkbox at "PSF" column of the dataset row should be displayed as selected. To get the averaged PSF stack itself, right-click and choose "_Point Spread Functions-> Average->Dispay only_". The plugin will output 32-bit stack of averaged PSF.
10) Convert the stack to 16-bit. Build a stack histogram in FIJI: "_Analyze->Histogram->Stack histogram_" and write down min max intensity values (they are probably 0 and 1). Select the averaged stack and in "_Brightness&Contrast_" FIJI dialog with button "Set" specify min max values from the histogram.
11) Run "_Image->Type->16-bit_" and save the averaged PSF on disk to be used for [Z-calibration](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-Z-calibration).

This workflow will average all detected points (beads). If you want to exclude some of them, after step 6) you can [remove some of them](https://imagej.net/plugins/bigstitcher/interest-point-management#remove-interactively) interactively.


