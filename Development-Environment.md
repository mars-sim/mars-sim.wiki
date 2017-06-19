# Development Environment

## (1). JDK requirement

### A. Binaries

Use Oracle's Java 8 JDK or the open source version of openJDK/openJFX.

see https://github.com/alexkasko/openjdk-unofficial-builds for installers on various platform or compiled openJDK/openJFX binaries.

As of 3.1.0-p6, the official repository for mars-sim has been switched from Sourceforge(SF)'s svn to GitHub(GH)'s git.

At the minimum, mars-sim requires Java SE Development Kit version 8u77 or higher. [OpenJDK](http://openjdk.java.net/) or [Oracle's JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) should work fine. 

> Note : as of version 3.1.0-p6, OpenJDK 8 with OpenJFX has been shown to work in ubuntu. see [issue 1](https://github.com/mars-sim/mars-sim/issues/1)

### B. Building from source

a. Oracle's instruction in https://wiki.openjdk.java.net/display/OpenJFX/Building+OpenJFX
b. https://github.com/hgomez/obuildfactory/wiki/How-to-build-and-package-OpenJDK-8-with-OpenJFX-on-Linux
c. https://github.com/dmlloyd/openjdk for various branches of openJDK.


## (2). Environment 

### A. Command Line
* [[Using Git|Setting Command Line Environment using Git]]
* [[via SVN|Setting Command Line Environment via SVN]]

### B. Eclipse IDE
* [[With EGit|Git version control with Eclipse (EGit)]]
* [[via SVN Client|Setting Up Eclipse IDE via SVN Client]]

Note: in order to avoid reporting changes due to # of white spaces in Eclipse. Check the box "Ignore white space" under the pull down menu `windows | preferences | General | Compare/Patch` so that Eclipse may ignore line-endings and white space changes.

### C. IntelliJ IDEA. see https://www.jetbrains.com/idea/

### D. Netbean IDE. see https://netbeans.org/

### E. Codacy code review, see https://www.codacy.com/app/mokun/mars-sim/dashboard?bid=4569479 

> Note : in all cases, the url for the current GH's repo is https://github.com/mars-sim/mars-sim.git. The old SF's SVN repo at https://svn.code.sf.net/p/mars-sim/code will be closed soon. Please switch to GH's repo asap.