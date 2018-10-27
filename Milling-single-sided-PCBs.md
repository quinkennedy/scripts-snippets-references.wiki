Most of this comes from the great walkthrough at https://www.inventables.com/projects/how-to-mill-a-through-hole-pcb

I will make my own notes as I proceed since I have managed to forget everything twice already.

1. [Gather up your tools and software (export from KiCad)](#step-1)
2. [Loading the GERBER file into FLATCAM](#step-2)
3. [Setting up the first layer.](#step-3)
4. [Creating the mill paths](#step-4)
5. [Saving the isolation trace Gcode.](#step-5)
6. [Working with Excellon layer for drilling our holes.](#step-6)
7. [Board cutout. (custom edition)](#step-7)
8. [Cutting Board](#step-8)
9. [Assembly](#step-9)

## Step 1

* Export Gerber & Drill files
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
  * Click _Generate Drill File_
    * Output directory: <date>\kicad_exports\
    * Drill Units: Millimeters
    * Zeros Format: Decimal format
    * Drill Map File Format: Gerber
    * Drill File Options: Merge PTH and NPTH holes into one file
    * Drill Origin: Auxiliary axis
    * Click _Drill File_
    * _\<filename\>.drl should be created in the selected directory
  * Click _Plot_
  * _\<filename\>-Edge.Cuts.gbr_ and _\<filename\>-F.Cu.gbr_ should be created in the selected directory
* Export Excellon file
  * You can close all KiCad windows

## Step 2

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

## Step 3

* Select F.Cu and go to _Selected_ tab
  * Confirm _Isolation Routing_ options
* Click _Generate Geometry_ under the _Isolation Routing_ section

## Step 4

* In the _Project_ tab, select the new __iso_ file and return to the _Selected_ tab
  * I change Cut Z to -0.075, the instructions say -0.065 but a higher value seems to give me more consistent results. Probably due to PCB warp or mill slop.
  * I want to monitor how it goes with the default _Travel Z_ of 2.54, but I expect lowering it to .15 as the instructions recommend would be good.
  * I changed the _Feed Rate_ to 64. The default of 76.2 seems fine, but [this calculator](https://daycounter.com/Calculators/GCode/Feed-Rate-Calculator.phtml) calculated 64 and the instructions caution that straight mills tend to need a slower feed rate than v-bits.
* Click _Generate_ under the _Create CNC Job_ section
  * This will generate an __iso_cnc_ file

## Step 5

* In the _Project_ tab select the new __iso_cnc_ file and then return to the _Selected_ tab
  * At the bottom of the tab, click _Export G-Code_
    * I created a _\<date\>\gcode\\_ directory and saved the file in there called _isolation_

## Step 6

* In FlatCAM go to File->Import Excellon and choose _\<date\>\kicad_exports\\<filename\>.drl_
* Select the .drl file in FlatCAMs _Project_ tab and then go to the _Selected_ tab
* Create CNC Job:
  * Cut Z: -1.85
    * My board is 1/16", then add the suggested margin for punch-through
  * Travel Z: 2.54, but .25 as suggested should be fine
  * Feed Rate: 20
* For each diameter in the Tools list, select the index, then click _Generate_
* Files will be generated as __cnc_, __cnc_1_, __cnc_2_ etc. I change the filenames to reflect the tool diameter.
  * select the __cnc_ file, and in _Selected_ change the _Name_ and hit [Enter].
* For each drill file:
  * Select the __cnc_ file and open the _Selected_ tab
  * Click _Export G-Code_ at the bottom
  * I put the file in _\<date\>\gcode\\_ and name it _drill_\<diameter\>_

## Step 7

* Select Edge.Cuts in the Project tab and go to the _Selected_ tab
* Isolation Routing:
  * Tool diameter: 1
    * I'm using 1mm diamond-cut flat tip router
  * Width (# passes): 1
* click _Generate Geometry_
* in Project tab select Edge.Cuts.gbr_iso
* click the "Edit Geometry" icon (also available via Edit->Edit Geometry)
  * Click "Add Polygon" icon
  * Click on the corners of the Edge.Cuts geometry in clockwise or counter-clockwise order. When you click on the last corner, hit [Space]
  * Click the _Select_ icon (or hit [esc])
  * select the generated isolation routing for the edge cut (inside and outside lines are the same geometry)
  * click _Cut Path_
  * select the inner line and click the _Delete Shape_ icon (or hit [minus]? Icon is on the far right, not _Delete_ toward the left)
  * Select the polygon you manually drew and _Delete Shape_
  * Click the _Update Geometry_ icon ("OK" icon)
* If you want to add tabs to keep the PCB connected during milling:
  * Select Edge.Cuts again and click _Edit Geometry_
  * Click _Add Rectangle_
  * Click to set first corner, click again to set second corner so rectangle overlaps like 2mm of board edge cut.
  * hit [esc]
  * select the board edge cut
  * hold [ctl] and select the rectangle
  * click the _Cut Path_ icon
  * select the rectangle, hit [minus]
  * click the OK icon
* In _Project_ tab, make sure Edge.Cuts.gbr_iso is selected and go to _Selected_ tab
* Create CNC Job:
  * Cut Z: -1.85
  * Travel Z: 2.54 (.5 or lower should be fine)
  * Feed Rate: 76.2 seems fine
  * Tool dia: 1
* click _Generate_
  * This will create an _Edge.Cuts.gbr_iso_cnc_ file
* in the _Project_ tab select the _Edge.Cuts.gbr_iso_cnc_ file and go to _Selected_ tab
* click _Export G-Code_
* save in _gcode\\_ as _edge_cuts_

## Step 8

I am using an X-Carve controlled by a RaspberryPi 3. I have landed on using [bCNC](https://github.com/vlachoudis/bCNC) because it is easy to run on the RaspberryPi and supports autolevelling which will correct for the tiniest warping of the PCB.

* On the RaspberryPi, bCNC just needs to be downloaded or cloned, and you can run the shell script straight away. It will open up a GUI, so you'll need to be logged into a Desktop environment.
* Open each file, you may need to change the file filter to "All files" because I think Flatcam saves without file extensions by default.
* Move the tool to the appropriate x/y coordinate and close to the PCB. Then I'll use the "zero X/Y" button.
* In the Probe screen, select the Autolevel functionality and then set up to probe a bunch of points on the PCB.
* Go into simple probe mode and probe for z0. Once your at z0, click "zero XYZ" and also "use as zero reference" for the autolevel data.
* now run the file!
* Every time you change the bit, re-probe and re-set XYZ zero as well as resetting the autolevel zero. You do not need to re-run the autoleveler though.

## Step 9

I have decided to use [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom). You just need to clone it somewhere, make sure you are using KiCad 5+, and the set up a symlink:
`cmd /c mklink /D "C:\Program Files\KiCad\share\kicad\scripting\plugins\InteractiveHtmlBom" C:\Users\quink\Documents\me\InteractiveHtmlBom`