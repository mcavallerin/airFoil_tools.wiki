# airFoil_tools (FreeCAD workbench concept)

## This workbench is intended for easy and fast generation way of airfoils profiles for CAD usage with FreeCAD (v0.18 tested).

## Comands:

### airFoilShape:

<img src="https://raw.githubusercontent.com/mcavallerin/airFoil_tools/master/Resources/icons/airFoilShaper.png" width="80" height="60" />

This command allow the creation of the air foil on XY plane and to draw different air foils at different offset location.
When clicked a pop-up window appears:

<img src="https://raw.githubusercontent.com/mcavallerin/airFoil_tools/master/wikiImages/popUp-window1.png" width="400" height="300" />

* Define maximum chamber [X...]: max camber m: [0-9]
* location of max chamber [.X..]: location of max chamber p: [0-9]
* define thickness [.XX]: max thickness [0-99] - (not over 40)
* chord length [mm]: self explanatory
* resolution [pts]: number of grid points for interpolation
* leading edge starting point [mm]: offset location on X axis
* profile plane offset [mm]: offset location of current airfoil on Z axis
* plot: preview of airfoil with current settings (after closing window default values resotored)
* linear spacing: points on X axis are equally spaced
* cosine spacing: used with higher chamber values for good approximation of the leading edge

You can insert multiple airfoils by clicking "Apply" button

"OK" button confirm and close pop-up window and generates bSplines on CAD tree








