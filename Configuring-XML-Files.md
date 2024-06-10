# Configuring XML Files
`Revised : 10 Jun 2024`

### Intro

This guide will get you started with editing the XML files.

Most of the Mars Simulation Project's configuration files are 
primarily written in XML format. Some are in JSON. 

At the beginning of a sim (whether it is starting a brand new sim, or loading from a new sim), the values/attributes/properties contained in these xml files will be *read* into your local machine's Java VM memory.

Most attributes and properties are designed to 
tolerate a range of values. However, they are not all 
created equal to have the same degree of user customization. 

Do file a [ticket](#issue) and discuss with us 
whatever you have in mind to change.

Note that when saving a sim, it will not alter any XML files. 

### Location

Since [r4971](https://github.com/mars-sim/mars-sim/commit/81635d7ae179365ed5914d0e161bc3509d0c50a4), 
we no longer keep all the XML files from being situated inside the mars-sim binary jar file. 

At startup, they are being copied into user's home directory.

Players may manipulate these XML files in /.mar-sim/xml folder.
 
### Backup

It is recommended that you make a backup of the original xml 
configuration file before editing them as edited XML files 
often contain errors that may result in a failure for mars-sim to boot up.

Whenever a new build or version of mars-sim is executed, it will attempt 
to compare the version content of the `version.txt` file in the `/.mars-sim/xml` 
folder to determine if it matches the core engine's build version. 

If they don't match, mars-sim will attempt to backup the existing XML files 
on user home into a new directory inside the `backup` folder. 

e.g. `/backup/${build_version}`, where ${build_version} could be, say, `5004`


### List of XML files

See [CONFIGURATION.md](https://github.com/mars-sim/mars-sim/blob/master/CONFIGURATION.md) 
for a full list of xml files currently designed to be loaded at startup.