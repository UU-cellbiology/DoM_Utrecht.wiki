This submenu deals with the calculation of axial (Z-axis) localization position for the astigmatic point spread function (PSF). It is usually introduced by [cylindrical lens](https://en.wikipedia.org/wiki/Cylindrical_lens). For the historical background and applications of this method, check these references [[1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1225486/)],[[2](https://aip.scitation.org/doi/10.1063/1.2437066)],[[3](https://www.science.org/doi/10.1126/science.1153529)]. In short, depending on the defocus value (distance in z from "true" focal plane), astigmatic PSF changes its shape from symmetrical Gaussian to asymmetrical, i.e. being more elongated either horizontally or vertically:
 
![example of astigmatic PSF](https://katpyxa.info/software/DoM/zcal/DoM-z-PSF_example.gif)

A typical workflow for this is the following: first you would need to **[[Make Z calibration]]** (click for instruction) using images of beads. This calibration will be used to [[Calculate Z values]] for the XY localizations. In addition, for multiple calibrations/setups, you can [[Save/Load or Show Z calibration]].

***


**NB:** After making a calibration, it will be **stored** in "ImageJ registry" and so further it will be used for Z position calculation. Keep in mind, that after you restart ImageJ/FIJI, the transform/calibration will still be there. For example, when you run [[Calculate Z values]], the plugin will not ask you for the calibration file. The current **stored** version of the calibration will be used for registration. But again, you can [look at it](https://github.com/ekatrukha/DoM_Utrecht/wiki/Save-Load-or-Show-Z-calibration), [save it](https://github.com/ekatrukha/DoM_Utrecht/wiki/Save-Load-or-Show-Z-calibration) to a disk or [load](https://github.com/ekatrukha/DoM_Utrecht/wiki/Save-Load-or-Show-Z-calibration) "to registry" another calibration file.

***