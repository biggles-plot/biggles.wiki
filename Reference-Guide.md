[reference-guide](Reference Guide) : [containers](Containers) : [components](Components) : [style](Style) : [config](Config) : [lightweight-plotting](Lightweight Plotting)

## Overview
Biggles provides a set of objects useful in the creation of scientific plots. Since the goal is complete customization, plots are created by composing sets of simple objects.

If you're new to Biggles, I suggest taking a look at the [examples](https://github.com/biggles-plot/biggles/tree/master/examples) first.

Biggles objects break into two categories: 

* [containers](Containers): Containers are things like plots and tables, and can be turned into graphical output. Containers can contain other containers.

  ```
  FramedArray
  FramedPlot 
  HammerAitoffPlot
  Plot
  Table
  ```  

* [components](Components): Components can't be visualized on their own, but only when added to containers. 

  ```
  Circle(s) Contour(s) Curve DataArc DataBox DataInset 
  DataLabel/Label DataLine/Line Density 
  Ellipse(s) ErrorBarsX/Y FillAbove FillBelow FillBetween 
  Geodesic Histogram LineX/Y LowerLimit 
  PlotArc PlotBox PlotInset/Inset PlotKey PlotLabel PlotLine 
  Point(s) Polygon Slope SymmetricErrorBarsX/Y UpperLimit
  ```

See the [style](Style), [config](Config) and [lightweight plotting](Lightweight Plotting) pages (linked above) for further information on using biggles.

## TeX emulation
Biggles includes a simple TeX emulator which recognizes subscripts, superscripts, and many of the math symbol definitions from Appendix F of The TeXbook. All text strings passed to Biggles are interpreted as TeX.

A few notes and extensions:

* You need to enclose math-mode material in `$`, i.e. `"$\alpha$"` not `"\alpha"`. 
* Normally, Python strings are interpreted as C strings. For example, `"\nu"` <==> [newline] + [character u]. One way around this is to use Python's raw string notation by prepending an `"r"` to the string (i.e., `r"\nu"`). Or you could say `"\\nu"`. 
* For a degree symbol (°), use `"\degree"` instead of `"^\circ"`.