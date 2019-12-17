# Configuring XML Files
`Revised : 15 Dec 2019`

Most of the Mars Simulation Project's configuration files are 
primarily written in XML format. Some are in JSON. 

This guide will get you started with editing the XML files.

They are NOT a part of any saved sims at all. 

At the beginning of a sim (whether it is starting a brand new sim, or loading from a new sim), the values/attributes/properties contained in these xml files will be *read* into the RAM

Most attributes and properties are designed to 
tolerate a range of values. However, they are not all 
created equal to have the same degree of user customization. 

Do file a [ticket](#issue) and discuss with us 
whatever you have in mind to change.


### Location

Since [r4971](https://github.com/mars-sim/mars-sim/commit/81635d7ae179365ed5914d0e161bc3509d0c50a4), 
we have relocated the XML files from inside the mars-sim jar file to user home folder.

Players may manipulate these XML files in /.mar-sim/xml folder.
 
### Backup

It is recommended that you make a backup of the original xml 
configuration file before editing it as the edited XML files 
often contain errors that can cause mars-sim fail to start.

Whenever a new version of mars-sim and is being run in user machine, it will attempts to compare the content of the `version.txt` file in the `/.mars-sim/xml` folder to determine if it matches the core engine's build version. 

If they don't match, mars-sim will attempt to backup the existing XML files on user home into a new directory inside the `backup` folder. e.g. `/backup/${build_version}`, where ${build_version} could be, say, `5004`


### List of XML files

| Filename | Purpose |
| --- | --- |
| buildings.xml | Define new buildings with functions |                  
| construction.xml | Define type of  foundations, frames and buildings |
| crew.xml | Store the alpha crew roster |
| crops.xml | Define food crops grown in greenhouses |
| foodProduction.xml | Define food technology related processes |
| landmarks.xml | Define landmarks on the surface of Mars |  
| malfunctions.xml | Define malfunctions that can occur in the sim |
| manufacturing.xml | Define manufacturing processes  |
| meals.xml | Define meal recipes |
| medical.xml | Define illnesses or treatments |
| minerals.xml | Define mineral types |
| part_packages.xml | Define part packages for initial settlements or resupplies from Earth |
| parts.xml | Define parts  |
| people.xml | Define properties related to settlers |
| resources.xml | Define resources |
| resupplies.xml | Define initial settlement resupply packages from Earth |
| settlements.xml | Store settlement templates and define properties related to settlements |           
| simulation.xml | Define simulation properties |
| vehicles.xml | Define properties related to vehicles and rovers |