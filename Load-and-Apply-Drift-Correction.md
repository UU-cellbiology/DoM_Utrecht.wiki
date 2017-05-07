Requires [[Results table]] loaded to ImageJ.  

During prior usage of [[Drift Correction]], plugin usually generates additional table with drift correction values looking like this:

![drift correction table](http://katpyxa.info/software/DoM/DoM_Drift_correction_table_.png)

It can be saved using _File..->Save_ menu on top of it in tab-delimited format.

Using this function this table would be loaded and applied to values of [[Results table]]. 

**Attention:** if drift correction table contains more or less frames than there are in [[Results table]], it will still load it and correct coordinates in the overlapping frame interval.