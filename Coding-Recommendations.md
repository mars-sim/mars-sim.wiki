# Coding Recommendations
`Revised : 31 May 2018`

The project uses the following guidelines : 

### Format with the standard rules

The easiest is to use the `autoformat` function (`Ctrl-Shift-F`) in Eclipse. 

Doing this before committing will make code much more readable due to indentations and other things.


### Remove unused codes

Remove class and external libraries that you no longer use or have need for in the future.

This makes it much easier for other contributors to get an overview of the whole project.

You can use the Problems tab in Eclipse to find out what is unused. 

Alternatively, the UDDetector plugin can find unused code for you.


### When using text in UI, try to use localization 

Note that English is in messages.properties in mars-sim-core's resources folder


### Tabs set to 4 spaces & consistent indentation.


### Consistent naming conventions (no Hungarian notation).


### Keep access to fields and methods as restricted as you can.

