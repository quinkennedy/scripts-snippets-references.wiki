Most of this comes from the great walkthrough at https://www.inventables.com/projects/how-to-mill-a-through-hole-pcb#step-2

I will make my own notes as I proceed since I have managed to forget everything twice already.

* Export a Gerber file
  * Create a PCB in KiCad using only traces on the F.Cu (front copper) layer
  * Create a directory with today's date and a subdirectory _kicad_exports_
  * In KiCad's Pcbnew, open the _.kicad_pcb_ file you want to mill.
  * Choose File -> Plot and review settings on Plot screen:
    * Plot Format: Gerber
    * Output directory: \<date\>\kicad_exports\
    * Layers: _F.Cu_ and _Edge Cuts_
    * Options: 
      * _Exclude PCB edge layer from other layers_ and _Use auxiliary axis as origin_
      * Default Line Width (mm): 0.1
    * Gerber Options: Format: 4.6 (unit mm)
    * Messages: Filter: All
      * Changing this section shouldn't affect the results of the export
  * Click _Plot_
  * _\<filename\>-Edge.Cuts.gbr_ and _\<filename\>-F.Cu.gbr_ should be created in the selected directory
  * You can close all KiCad windows
* Open FlatCAM
* In the Options tab
  * Units: mm
  * Gerber Options: 
    * Isolation Routing: 
      * Tool dia: 0.5
      * Width (# passes): 1
    * Board cutout -- only able to do square cutouts. I will walk through doing custom cutouts.
* Open both .gbr files inside FlatCAM
* I then saved the project as _flatcam_project_ in the dated directory
* Select F.Cu and go to _Selected_ tab
  * Confirm _Isolation Routing_ options
* Click _Generate Geometry_ under the _Isolation Routing_ section
* In the _Project_ tab, select the new __iso_ file and return to the _Selected_ tab
  * I change Cut Z to -0.075, the instructions say -0.065 but a higher value seems to give me more consistent results. Probably due to PCB warp or mill slop.
  * I want to monitor how it goes with the default _Travel Z_ of 2.54, but I expect lowering it to .15 as the instructions recommend would be good.
  * I changed the _Feed Rate_ to 64. The default of 76.2 seems fine, but [this calculator](https://daycounter.com/Calculators/GCode/Feed-Rate-Calculator.phtml) calculated 64 and the instructions caution that straight mills tend to need a slower feed rate than v-bits.
* Click _Generate_ under the _Create CNC Job_ section
  * This will generate an __iso_cnc_ file

