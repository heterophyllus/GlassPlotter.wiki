# Glassmap

![GlassmapPgFVd](image/Glassmap_PgFVd.png)


## Interfaces
Clicking each action in 'Tools' menu creates a subwindow.

In every glass map, mouse scrolling and dragging can be used to zoom in/out or move the area.

When a text label is selected, the neighboring glasses are listed in "Neighbors" tab.
"Show datasheet" button provides datasheet of the selected glass in the list.

## User Defined Curve

### Formula
An additional curve defined by the following formula can be plotted.  Pay attention to the reversed horizontal axis in the glass map.  

   <img src="https://latex.codecogs.com/png.latex?y=C_{0}&plus;C_{1}x&plus;C_{2}x^2&plus;C_{3}x^3" />

### Fitting
Curve fitting tool is provided.
Input (X, Y) coordinates (and comments if you need), and the polynomial coefficients will be automatically calculated.

Coordinates can be also determined by selecting the glass in glassmap.

### Preset
The coefficients can be saved to or loaded from "preset".  The preset data will be stored into .ini file in the directory "(ApplicationDir)/INI/".

