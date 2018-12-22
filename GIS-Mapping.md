# GIS Mapping

`Revised : 23 Dec 2018`

We are looking into unifying the Mars Navigator Tool and the Settlement Map tool into one single map that is pannable and zoomable using JavaFX's scene graph. 

It should have different map layers like elevation data, landmark names, mineralogical surveys, climate data, etc. 

As we adopt [GIS file formats](https://en.wikipedia.org/wiki/GIS_file_formats), players may develop their own maps for imports or uses some of those from public repositories. 

We may look into reusing the mapping tools from existing projects such as 
- Celestia for orbits and rendering of planetary bodies
- [Java Mission-planning and Analysis for Remote Sensing](https://jmars.mars.asu.edu/)(JMARS) from the Mars Space Flight Facility of the Arizona State university.

Both Celestia and JMARS are open source. JMARS was written in java for accessing and displaying various Mars map layers.