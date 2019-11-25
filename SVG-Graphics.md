## SVG Graphics
`Revised : 25 Nov 2019`

The `mars-sim ui` sub-module is integrated with SVG graphics.

The mapping for finding the SVG file for an object in the settlement view is defined in [svg_image_mapping.properties](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-ui/src/main/resources/svg/svg_image_mapping.properties). It
is read by [SVGMapUtil](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-ui/src/main/java/org/mars_sim/msp/ui/swing/tool/settlement/SVGMapUtil.java)'s `loadSVGImageMappingPropertiesFile()` method.

For example, for defining a graphic for the "lander hab", the file needs a line:

`building.lander_hab = lander_hab.svg`

> Note 1: the definition of a building is in buildings.xml. For a construction foundation/site/frame, it's in construction.xml.

There are the following phase keywords for picking a svg graphic object :

* building
* building_connector
* construction_stage
* vehicle
* vehicle.attachment_part
* vehicle.loading
* vehicle.maintenance

The default size of the SVG file does not matter, it is scaled automatically to the dimensions of the building.


