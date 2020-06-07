
# Transmittance Plot

![TransmittancePlot](image/TransmittancePlot.png)

## Interfaces
This subwindow plots internal transmittance against wavelength.
The transmittance depending thickness is calculated:  
<img src="https://latex.codecogs.com/png.latex?T=T_0^{\frac{d}{d_0}}" title="T=T_0^{\frac{d}{d_0}}" />

where T0 and d0 are the reference transmittance and thickness given in the AGF file respectively.  

Since transmittance is computed using spline interpolation, the values outside the range originally contained in AGF are weird.


## Reference
- [Schott Technical Documents](https://www.us.schott.com/advanced_optics/english/knowledge-center/technical-articles-and-tools/tie.html)

