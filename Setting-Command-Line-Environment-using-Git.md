# Setting Command Line Environment using Git

## (1) Required Development Software

As of 3.1.0-p6, Mars Simulation Project has switched the repository from Sourceforge(SF)'s SVN to GitHub(GH)'s Git. 

At the minimum, mars-sim requires the following software for checking out, building, and running from the command line: 

 a. A Java SE Development Kit version 8u77 or higher. [OpenJDK](http://openjdk.java.net/) or [Oracle's JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) should work fine. 
 
 Note : as of version 3.1.0-p6, use Oracle's JDK. OpenJDK/OpenJFK does NOT work. see [discussions]( https://github.com/mars-sim/mars-sim/issues/1)
 
 b. [Maven](http://maven.apache.org/) version 3.0 or newer. 

 c.  GitHub's [Git](https://help.github.com/articles/set-up-git/)

## (2) Checking out from GitHub's Repository

a. If you are a developer on the project and have read/write access to the code repository, you can check the code out the code as follows: 
    
> git checkout https://github.com/mars-sim/mars-sim.git

## (3) Building and Running mars-sim 

### Method 1

a. From the directory in which you checked out the Mars Simulation Project code, go to the "mars-sim" subdirectory. 
    
b. Run the following three commands in one line to compile the classes in all of the maven projects. 
    
    mvn clean package install

Note that this will wipe clean the old compiled files, run unit tests on all of the maven projects and generate artifact jar files for them in the local maven repository. 

c. Go to the mars-sim-main/target/ directory. You should see the compiled jar called "mars-sim-main-version#-jar-with-dependencies.jar".  

d. To start the simulation, just double click this jar to run it. 

e. Alternatively, you may want to see the logging statements in the console by typing in the following to start the simulation: 

    java -jar mars-sim-main-version#-jar-with-dependencies.jar 
    

## (4) Working with the Subversion Code Repository

A. Get the trunk branch and make a copy of the git on your hard drive. The Subversion bridge maps trunk to the Git HEAD branch (which is usually master). Type:

   git clone https://github.com/mars-sim/mars-sim.git

   git pull origin master

   git branch mars-sim

Note: step A above only needs to be done once

B. If other developers have committed changes recently

i. Get an empty checkout of the branches directory where all of the non-HEAD branches live and making feature branches :

    [...]

ii. Update the trunk branch, type : 

    [...]

iii. To see what files are different from your local checked-out copy of the project and the subversion repository, type: 
    
    git status

C. If you want to commit changes 

i. Get an empty checkout of the branches directory where all of the non-HEAD branches live and making feature branches :

    [...]

ii.  Add new features and bug fixes

    git add [files I've changed]

iii.  To commit the changes in your local checked-out copy of the project back into the repository, type: 
    
    git commit -m '[message]'
    git push

Note: see GH's help on [Support for Subversion clients](https://help.github.com/articles/support-for-subversion-clients/). 

Note : for more information on using subversion, see [Version Control with Subversion](http://svnbook.red-bean.com/en/1.7/). 