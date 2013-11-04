## 0.2.4
- added automatic image width and height estimation (max X and Y) in the Reconstruction;
- fixed exception handling during fitting (error with inverse matrix). Some detected spots occasionally were lost because of it;
- fixed some names in the Reconstruction dialog (again). Still this version should be compatible with script;
- in Results table generated after linking I've substituted column 'mark last detections' for 'reverse number of a particle in track' column. It seems to be much more general and universal solution;
- fixed displaying particles at 'Linking'. Now particles could be shown separately without tracks (before it was only together).

## 0.2.3
- another fix in linking of tracks, now indeed the closest detected particle is used (Eugene);
- another fix in names of fields in "Reconstruction" module (Bas).

## 0.2.0
- fixed names of fields and interface of the "Reconstruction" module. Now it is possible to call it correctly from a macro;
- fixed linking of tracks, especially frame's gaps handling;
- added export of tracks to [MTrackJ](http://www.imagescience.org/meijering/software/mtrackj/);