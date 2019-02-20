# airFoil_tools (FreeCAD workbench concept)

## This workbench is intended for easy and fast generation of airfoils with FreeCAD (v0.18 Assembly3 fork tested).
## Concept:
All foils lies on XY plane.
At this stage only 4digit NACA allowed.
master --> assy3 fork of FreeCAD
FreeCAD_daily --> FC 0.18
##Requirements:
* FreeCAD 0.18 daily or higher, working better on ass3 fork of FreeCAD
* numpy module
* matplotlib module

Development note: trying to merge on master branch the daily version.

## Commands:
### airFoil2D:

<img src="https://raw.githubusercontent.com/mcavallerin/airFoil_tools/master/Resources/icons/airFoilShaper.png" width="80" height="60" />

This command allows the creation of the airfoils on XY plane and to draw them at different offset location along X and Z Axis.
When clicked a pop-up window appears:

![](https://github.com/mcavallerin/airFoil_tools/blob/master/wikiImages/popUp-window1.png)
width="400" height="300" />

* Define maximum chamber [X...]: max camber m: [0-9]
* location of max chamber [.X..]: location of max chamber p: [0-9]
* define thickness [.XX]: max thickness [0-99] - (not over 40)
* chord length [mm]: self explanatory
* resolution [pts]: number of grid points for interpolation
* leading edge offset [mm]: offset location of current airfoil on X axis
* profile plane offset [mm]: offset location of current airfoil on Z axis
* plot: preview of airfoil with current settings (after closing window default values resotored)
* linear spacing: points on X axis are equally spaced
* cosine spacing: used with higher chamber values for good approximation of the leading edge

Plot window, allow you to preview the foil (values not kept).
You can insert multiple airfoils by clicking "Apply" button; "OK" button confirm and close pop-up window.
Each time a foilSketchX (X progressive Number) it's generated.

FC 0.18-daily: Label 2 on property shows information for current airfoil
FC 0.18 assy3 fork: Description shows information for current airfoils

e.g. 4415c100.0r100, where 4415 = NACA4digit c100.0 = chordlenght r100 = resolution points

## Generation Commands:
### wingExtruderPipe:
This command use additivePipe PartDesign WB to generate the foils; it generates automatically a path along the leading edge of each foil.
Options available as for original command, after creation, on property tab.

### wingExtruderLoft:
This command use loft PartDesign WB to generate the foils
Options available as for original command, after creation, on property tab.

## Edit Commands:

### insertFoil:
This command allow to a single foil on a 3D feature after it has been created.

### replaceFoil:
This command allow to replace a single foil on a 3D feature.


### replaceProfile:
This command allow to replace the Profile sketch on a 3D feature.





