# Tools

After AGF files were loaded, Clicking each action inside of 'Tools' menu creates a subwindow.

## Glassmap

![GlassmapPgFVd](image/Glassmap_PgFVd.png)

This application supports several kinds of glassmaps.  
On each glassmap, zooming or dragging the graph can be controled with mouse.  
1. Glass Catalog
   To toggle the checkbox named "Plot" set/unset the scatter points visible.
   Similarly, the checkbox named "Label" switches the text labels expressing glass names.
2. User Defined Curve  
   User defined curve can be plotted using the following formula. Please be careful that the horizontal axis is reversed.  
   <img src="https://latex.codecogs.com/png.latex?y=C_{0}&plus;C_{1}x&plus;C_{2}x^2&plus;C_{3}x^3" />

3. Neighbors  
   When text label is selected, the names of neighboring glasses are listed up.
   With the glass name in the list selected, pushing the button shows its datasheet dialog.

## Dispersion Plot
![DispersionPlot](image/DispersionPlot.png)

This subwindow plots index against wavelength. Up to 5 graphs can be plotted.  
See also [Appendix](Appendix) for definition of dispersion formula.

## Transmittance Plot
![TransmittancePlot](image/TransmittancePlot.png)

This subwindow plots internal transmittance against wavelength.
The transmittance depending thickness is calculated:  
<img src="https://latex.codecogs.com/gif.latex?T=T_0^{\frac{d}{d_0}}" title="T=T_0^{\frac{d}{d_0}}" />

where T0 and d0 are the reference transmittance and thickness given in the AGF file respectively.  

Since transmittance is computed using spline interpolation, the values outside the range contained in AGF seem suspicious.


## Datasheet  
This function shows the datasheet dialog of the individual glass.

## Catalog View
This function shows an individual glass catalog in table format.
