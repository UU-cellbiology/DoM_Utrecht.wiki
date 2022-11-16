## Import

Plugin can import localization files from [ThunderSTORM](https://github.com/zitmen/thunderstorm) and cvs files from [ONI Nanoimager](https://oni.bio/nanoimager)

Tracks can be imported from [MTrackJ format](http://www.imagescience.org/meijering/software/mtrackj/format/) or [TrackMate](https://imagej.net/plugins/trackmate/) XML format (created by selecting "Export tracks to XML file" option in the last dialog window of TrackMate and pressing "Execute" button).

After the import of tracks, it is possible to localize detections using [[Detect Molecules]] command with **Task** option _Fit detected molecules_, it will preserve tracks information and after that, it can be exported back to MTrackJ.

## Export
### ThunderSTORM
[[Results table]] can be exported to [ThunderSTORM](https://github.com/zitmen/thunderstorm) format. To do that, you need to provide camera parameters (see description [here](https://github.com/zitmen/thunderstorm/wiki/Guidelines-for-the-choice-of-parameters#camera)):   


![TS export window](http://katpyxa.info/software/DoM/TS_export.png)

### ONI Nanoimager
Well, basically results can be exported to cvs files in [ONI Nanoimager](https://oni.bio/nanoimager) format.

### Fairy dust
[[Results table]] can be exported to [Fairy Dust](https://www.evernote.com/shard/s2/sh/3c25194a-e450-4f2b-840f-c1f31cf12ab9/bd1dcfa87aeedec8) browser-based 3D visualization tool by [Felix Woitzel](https://twitter.com/Flexi23).   
A running copy of viewer is available [here](http://katpyxa.info/web/pointcloud-loader/).

### MTrackJ
[[Results table]] after run of [[Link Particles to Tracks]] module can be exported to [MTrackJ](https://imagescience.org/meijering/software/mtrackj/) mdf format.  

