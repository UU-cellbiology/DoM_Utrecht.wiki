### General overview

After [[installation|How to install plugin]] of plugin it will appear in the **Analyze** submenu of ImageJ (not Plugins):
![position of plugin](http://katpyxa.info/software/DoM/DoM_location.v.1.1.5.png) 

By clicking on it plugin's main menu with most common tasks will be shown: 

![Main Menu](http://katpyxa.info/software/DoM/DoM_main_menu.v.1.1.5.png)

Typical workflow is following: first open your image/movie with single molecules in ImageJ and start with **[[Detect Molecules]]** option. Plugin will detect and fit particles on image and compile results in [[Results table]] that will be shown in the end of the detection\analysis.

To build superresolution image use **[[Reconstruct Image]]** menu. It will render all detected localizations using **[[Results table]]**. The last one is just regular ImageJ table and can be stored as tab-separated values, saved, loaded, modified, etc.

**[[Drift Correction]]** module will use cross-correlation function to correct for possible drift of microscope's stage during acquisition. It can be stored and loaded later using [[Load and Apply Drift Correction]] menu.

There is a set of tools to analyze 3D [astigmatism](https://en.wikipedia.org/wiki/Cylindrical_lens) [LM](https://en.wikipedia.org/wiki/Super-resolution_microscopy#Localization_microscopy) data: **[[Z axis (astigmatism)]]** consisting of [[Make Z calibration]], [[Calculate Z values]], [[Save/Load or Show Z calibration]].

To register channels of different colors and account for [chromatic aberration](https://en.wikipedia.org/wiki/Chromatic_aberration) on subpixel level, use **[[Chromatic correction]]** submenu. First you would need to [[Make chromatic calibration]], before you can apply it for localized Results [Table correction](https://github.com/ekatrukha/DoM_Utrecht/wiki/Chromatic-correction#table-correction) or raw [Image or stack correction](https://github.com/ekatrukha/DoM_Utrecht/wiki/Chromatic-correction#image-or-stack-correction).

**[[Link Particles to Tracks]]** function will use detection results to construct tracks from particles' localization at different frames. These results can be used to [[load/save your tracks|MTrackJ export import]] in [MTrackJ](http://www.imagescience.org/meijering/software/mtrackj/) plugin format for further editing.

[[Sort Results]] will sort columns of [[Results table]] in ascending or descending order (I'm surprised ImageJ cannot do it on its own).

Last two menus "Load" and "Save" particles in "old DoM format" intended for reverse compatibility with previous versions of plugin.

***
 Here is list of links to wiki pages with detailed description of each function:
* **[[Detect Molecules]]** 
* **[[Reconstruct Image]]** 
* **[[Results table]]** 
* **[[Drift Correction]]** 
* **[[Load and Apply Drift Correction]]** 
* **[[Z axis (astigmatism)]]**
* **[[Chromatic correction]]**
* **[[Link Particles to Tracks]]** 
* **[[MTrackJ export import]]** 
