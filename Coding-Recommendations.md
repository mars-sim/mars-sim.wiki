# Coding Recommendations
`Revised : 28 Dec 2018`

The project uses the following guidelines : 

### Format with the standard rules

The easiest is to use the `autoformat` function <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> in Eclipse. 

Doing this before committing will make code much more readable due to indentations and other things.


### Remove unused codes

Remove class and external libraries no longer being used or needed in the future.

This makes it much easier for other contributors to get an overview of the whole project.

One may use the `Problems tab` in Eclipse to find out what is unused. 

Alternatively, the UDDetector plugin can find unused code for you.


### Localization 

When using text in UI, apply language localization as much as possible.

> Note that English is in `messages.properties` in mars-sim-core's /resources folder

### Indentation

Tabs set to *4 white spaces*. Be consistent with indentation.


### Consistent Naming Conventions 

Use [CamelCase](https://www.javatpoint.com/java-naming-conventions ) instead of Hungarian notation.

If setting up an enum class for the class `ABC`, name it as `ABCType`. 


### Controlling Access

Keep access to fields and methods as restricted as you can.


### Others 

For other topics. See [decent-code](https://robatwilliams.github.io/decent-code/)