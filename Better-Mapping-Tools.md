# Better Mapping Tools

`Revised : 23 Dec 2018`

We are looking into unifying the Mars Navigator Tool and the Settlement Map tool into one single map that is scalable and zoomable using JavaFX's scene graph. 

It should have different map layers like elevation data, landmark names, mineralogical surveys, climate data, etc. 

If we adopt GIS file formats, we may let players develop their own maps for imports. 

We may look into reusing the mapping tools from existing projects such as 
- Celestia for orbits and rendering of planetary bodies
- [Mission-planning and Analysis for Remote Sensing](https://jmars.mars.asu.edu/ or http://oss.mars.asu.edu/svn/jmars/)(JMARS) from the Mars Space Flight Facility of Arizona State university

Both Celestia and JMARS are open source projects. JMARS was written in java for accessing and displaying various Mars map layers.