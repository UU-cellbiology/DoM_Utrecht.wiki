This page contains step-by-step description of [[Z axis (astigmatism)]]<sup>(check it first)</sup> PSF calibration. Usually, this procedure is iterative, meaning you'll probably need to try it a couple of times, before getting optimal results (especially on the very first try).

### Input calibration data

Before running this wizard, as an input, you'll need to prepare a Z-stack of point spread function (PSF). For this purpose, usually you need a sample with some sub-diffraction objects (Tetraspeck beads, quantum dots, etc). The calibration will be more reliable if these beads are located on the same coverslip as the imaged sample. In principle, a Z-stack of a single bright bead can be used, but it is better to use averaged image of the PSF. For that, we wrote short [[Extracting 3D PSF]] instructions. 
  
Ideally, this Z-stack will be cropped in all dimensions so that there is a single PSF located at its center: 

![example of astigmatic PSF](https://katpyxa.info/software/DoM/zcal/DoM-z-PSF_example.gif)

Once you have this data, open it in ImageJ/FIJI and go to

_Analyse -> DoM vX.X.X -> Z axis (astigmatism) -> Make-Z-calibration_

### Z calibration parameters

The following dialog should be displayed:

![parameters of z-stack](https://katpyxa.info/software/DoM/zcal/DoM-z_first_menu.png)

To create a calibration, the plugin needs to detect and fit an image of PSF at each slice on Z-stack. In case there is more than one detection per slice, the plugin first will perform ["tracks" linking](https://github.com/ekatrukha/DoM_Utrecht/wiki/Link-Particles-to-Tracks). Then it will use only the longest track detections (spanning most of the slices) as a calibration input. 

  
So the first parameter "_Make z-calibration from_" defines if the calibration will be made directly from the Z-stack (_Image stack_) by detecting/fitting spots. In this case, after clicking "OK" button, the plugin will prompt a [[Detect Molecules]] dialog. The detections will be automatically linked to a track using a displacement value of 4 pixels.  
  
Sometimes it is more convenient to perform detection in advance and try different detection/linking parameters. For this case, one can choose "_Particle Table_" value, the plugin will load detections/fittings directly from the current [[Results table]]. This method allows tweaking [[Link Particles to Tracks]] parameters manually. Again, only the data from the longest track in the Results table will be used.

The second parameter "_Spacing between Z planes_" is, well, the distance between z planes of the calibration data, i.e. Z-step of the stage during beads acquisition.

The third parameter "_Upper R^2 threshold_" allows filtering poorly fitted spots based on the "[goodness of fit](https://en.wikipedia.org/wiki/Coefficient_of_determination)" criteria. 

The last parameter "_Account for "wobbling" in X and Y_" allows to compensate for the change of lateral (XY) coordinates along Z axis (we recommend to use it).

After clicking "OK" button, in case of "_Image stack_" option, a detection dialog should appear. If you use "_Particle table_", the plugin will proceed straight to the fitting.

### Fit Z-calibration

This dialog performs Z calibration fitting. Upon the start, the following window is displayed:

![initial fitting dialog](https://katpyxa.info/software/DoM/zcal/DoM-z-fit_initial.png) 

The left top plot displays the width and the height of the PSF at each slice (Z position). The bottom left plot shows the subtracted values. This is the data that will be fitted and the fit will be later used to calculate z-coordinate.

Two plots on the right side depict changes in X and Y coordinates along the z-axis and will be used for "XY wobbling" correction.

The parameters on the top of the dialog specify the fitting range and the position of zero Z. The data from the left bottom plot will be fitted with a [polynomial function](https://en.wikipedia.org/wiki/Polynomial) _**y**_=P(_**x**_) with a degree, specified by the parameter on the top right corner of the dialog (1, 2 or 3).

In spite of the appearance of the bottom left plot, the fitting treats PSF's _(width-height)_ as a polynomial **_x_** coordinate and _Z position_ as a _**y**_ coordinate. Later, at the [[Calculate Z values]] stage, the plugin will put the value of an individual spot _(width-height)_ into the fitted polynomial and get its _Z position_. 