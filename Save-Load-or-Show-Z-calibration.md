Once again, after [making a Z calibration](https://github.com/ekatrukha/DoM_Utrecht/wiki/Make-Z-calibration), it will be stored in "ImageJ registry" and so further it will be used for Z position calculation. Keep in mind, that after you restart ImageJ/FIJI, the transform/calibration will still be there. For example, when you run [Calculate Z values](https://github.com/ekatrukha/DoM_Utrecht/wiki/Calculate-Z-values), the plugin will not ask you for the calibration file. The currently stored version of the calibration will be used for registration. 

You can see the currently stored calibration parameters (coefficient of polynomial fits) by running  
_Analyse -> DoM vX.X.X -> Z axis (astigmatism) -> Show stored Z calibration_

and the plugin will output its details to the Log window of ImageJ:  
![calibration example](https://katpyxa.info/software/DoM/zcal/DoM-z-calibration.png)

In addition to the fitted coefficients, the plugin stores the date/time of the calibration creation for convenience.  
Functions
_Analyse -> DoM vX.X.X -> Z axis (astigmatism) -> Save/Load Z calibration_

allow to save/load calibration data as a text file.