# GIS Mapping

`Revised : 23 Dec 2018`

We are looking into unifying the Mars Navigator Tool and the Settlement Map tool into one single map that is pannable and zoomable using JavaFX's scene graph. 

It should have different map layers like elevation data, landmark names, mineralogical surveys, climate data, etc. 

As we adopt [GIS file formats](https://en.wikipedia.org/wiki/GIS_file_formats), players may develop their own maps for imports or uses some of those from public repositories. 

We may look into reusing the mapping tools from open source projects such as 
- [Celestia](https://github.com/CelestiaProject/Celestia) for orbits and rendering of planetary bodies
- [Java Mission-planning and Analysis for Remote Sensing (JMARS)](https://jmars.mars.asu.edu/) from the Mars Space Flight Facility of the Arizona State university. JMARS, written in Java, has the ability to display various Mars map layers.