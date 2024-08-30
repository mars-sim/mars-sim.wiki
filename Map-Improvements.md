# Map Improvements

`Revised : 29 Aug 2024`

Before v3.07, Mars Navigator Tool has a 150x150 pixels globe and a 300x300 detail map. 

Starting in v3.1.0, Mars Navigator has a 300x300 pixel globe as well as a 300x300 detail map. 

Starting in v3.7.0, in this [commit](https://github.com/mars-sim/mars-sim/issues/942), we remove the need to render a separate Mars globe.

As of this moment in v3.8.0, we have settled for a square box of 512x512 pixels.

In this [commit](https://github.com/mars-sim/mars-sim/issues/895), we enlarge the map box size from 300x300 in Mars Navigator.

In this [commit](https://github.com/mars-sim/mars-sim/issues/852), we 

In this [commit](https://github.com/mars-sim/mars-sim/commit/a567859472f3ab9a9c7f4b07b15ca0fce298ccc4), the surface map can be of a variable size.

The project [Improve Map Display](https://github.com/orgs/mars-sim/projects/8) captures a number of improvements to be made in mars-sim.

## Future Work: 

1. May consider using JMonkey Engine (JME) to create more dynamic 3D maps. 
2. May use a mashup with Google Mars to zoom in on Mars. 
3. May use the Java version of NASA World Wind to create a dynamic map/globe (Thanks to Paul Speed for this suggestion !)

Feel free to add more ideas to this page or add to its discussion.