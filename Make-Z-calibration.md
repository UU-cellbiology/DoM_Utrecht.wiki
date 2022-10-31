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

  
So the first parameter "_Make z-calibration from_" defines if the calibration will be made directly from the Z-stack (_Image stack_) by detecting/fitting spots. In this case, after clicking "OK" button, the plugin will prompt a [[Detect Molecules]] dialog.  
  
Sometimes it is more convenient to perform detection in advance and try different detection parameters. For this case, one can choose "_Particle Table_" value, the plugin will load detections/fittings from the current [[Results table]]. In this case it is recommended to use [[Link Particles to Tracks]] 
  