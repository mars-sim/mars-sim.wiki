The mapping for finding the SVG file for an object in the settlement view is defined in the following file:

mars-sim-ui/src/main/resources/svg/svg_image_mapping.properties

For example, for defining a graphic for the "lander hab", the file needs a line:

`building.lander\ hab = lander_hab.svg`

There are the following phase keywords for picking a graphic:

* building
* building_connector
* construction_stage
* vehicle
* vehicle.attachment_part
* vehicle.loading
* vehicle.maintenance



The default size of the SVG file does not matter, it is scaled automatically to the dimensions of the building.


