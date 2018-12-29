# Coding Recommendations
`Revised : 28 Dec 2018`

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


### Indentation

Tabs set to 4 spaces. Be consistent with indentation.


### Consistent Naming Conventions 

Use CamelCase instead of Hungarian notation.

see https://www.javatpoint.com/java-naming-conventions 

If setting up an enum class for the class `ABC`, name it as `ABCType`. 


### Controlling Access

Keep access to fields and methods as restricted as you can.

### Others 

For other topics. See [decent-code](https://robatwilliams.github.io/decent-code/)