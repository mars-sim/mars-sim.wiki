# Coding Recommendations
`Revised : 31 May 2018`

Herein are a few basic recommendations for contributing to mars-sim:

### Format with the standard rules

The easiest is to use the `autoformat` function (`Ctrl-Shift-F`) in Eclipse. 

Doing this before committing will make code much more readable due to indentations and other things.


### Remove unused codes

Remove class and external libraries that you no longer use or have need for in the future.

This makes it much easier for other contributors to get an overview of the whole project.

You can use the Problems tab in Eclipse to find out what is unused. 

Alternatively, the UDDetector plugin can find unused code for you.