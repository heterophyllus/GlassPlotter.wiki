# Plot Tools

By clicking the menu inside of Tools menu, each subwindow appears.

## Glassmap
This application supports several kinds of glassmaps.
Mouse scroll controls zooming the graph.

![GlassmapPgFVd](image/Glassmap_PgFVd.png)

1. Glass Catalog control  
   To toggle the checkbox named "Plot" set/unset the scatter points visible.
   Similarly, the checkbox named "Label" switches the text labels expressing glass names.
2. User Defined Curve  
   User defined curve can be plotted using the following formula. Please be careful that the horizontal axis is reversed.  
   <img src="https://latex.codecogs.com/png.latex?y=C_{0}&plus;C_{1}x&plus;C_{2}x^2&plus;C_{3}x^3" />

3. Neighbors  
   When text label is selected, neighboring glass name is listed up.
   With the glass name in the list selected, pushing the button shows its datasheet dialog.

## Dispersion Plot
![DispersionPlot](image/DispersionPlot.png)
This subwindow plots index against wavelength.Up to 5 graphs can be plotted.  
See also [Appendix](Appendix) for definition of dispersion formula.

## Transmittance Plot
![TransmittancePlot](image/TransmittancePlot.png)
This subwindow plots internal transmittance against wavelength.
The transmittance depending thickness is calculated:  
<img src="https://latex.codecogs.com/png.latex?T&space;=&space;T_0\frac{d}{d_0}" title="T = T_0\frac{d}{d_0}" />

where T0 and d0 are the reference transmittance and thickness given in the AGF file respectively.  Transmittance is computed using spline interpolation.


