# Glassmap

![GlassmapPgFVd](image/Glassmap_PgFVd.png)


## Interfaces
Clicking each action inside of 'Tools' menu creates a subwindow to show a glass map.

In every glass map, mouse scrolling and dragging are available.

When text label is selected, neighboring glasses are listed in "Neighbors" tab.
"Show datasheet" button will show datasheet of the selected glass in the list.

## User Defined Curve

### Formula
User defined curve can be plotted using the following formula.  Note that the horizontal axis in glassmap is reversed.  

   <img src="https://latex.codecogs.com/png.latex?y=C_{0}&plus;C_{1}x&plus;C_{2}x^2&plus;C_{3}x^3" />

### Fitting
Curve fitting tool is sometimes helpful.
Input (X, Y) coordinates (and comments if you need), and the polynomial coefficients will be calculated.

Coordinates can be also determined by selecting the glass in glassmap.

### Preset
The coefficients can be saved to or loaded from "preset".  The preset data will be stored into .ini file in the directory "(ApplicationDir)/INI/".

