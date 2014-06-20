[overview](biggles reference guide) : [containers](Containers) : [components](Components) : [style](Style) : [config](Config) : [lightweight plotting](Lightweight Plotting)

## Overview
Biggles provides a set of objects useful in the creation of scientific plots. Since the goal is complete customization, plots are created by composing sets of simple objects.

If you're new to Biggles, I suggest taking a look at the [examples](https://github.com/nolta/biggles/tree/master/examples) first.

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
  Circle(s)           Geodesic
  Contour(s)          Histogram
  Curve               LineX
  DataBox             LineY
  DataInset           PlotBox
  DataLabel/Label     PlotInset/Inset
  DataLine/Line       PlotKey
  Ellipse(s)          PlotLabel
  ErrorBarsX          PlotLine
  ErrorBarsY          Point(s)
  FillAbove           Slope
  FillBelow           SymmetricErrorBarsX
  FillBetween         SymmetricErrorBarsY
  ```

See the [style](Style), [config](Config) and [lightweight plotting](Lightweight Plotting) pages (linked above) for further information on using biggles.

## TeX emulation
Biggles includes a simple TeX emulator which recognizes subscripts, superscripts, and many of the math symbol definitions from Appendix F of The TeXbook. All text strings passed to Biggles are interpreted as TeX.

A few notes and extensions:

* You need to enclose math-mode material in `$`, i.e. `"$\alpha$"` not `"\alpha"`. 
* Normally, Python strings are interpreted as C strings. For example, `"\nu"` <==> [newline] + [character u]. One way around this is to use Python's raw string notation by prepending an `"r"` to the string (i.e., `r"\nu"`). Or you could say `"\\nu"`. 
* For a degree symbol (°), use `"\degree"` instead of `"^\circ"`.