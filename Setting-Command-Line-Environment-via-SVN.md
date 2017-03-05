# Setting Command Line Environment via SVN

## (1) Required Development Software

As of 3.1.0-p6, Mars Simulation Project has switched the repository from Sourceforge(SF)'s SVN to GitHub(GH)'s Git. 

At the minimum, mars-sim requires the following software for checking out, building, and running from the command line: 

 a. A Java SE Development Kit version 8u77 or higher. [OpenJDK](http://openjdk.java.net/) or [Oracle's JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) should work fine. 
 
 Note : as of version 3.1.0-p6, use Oracle's JDK. OpenJDK/OpenJFK does NOT work. see [discussions]( https://github.com/mars-sim/mars-sim/issues/1)
 
 b. [Subversion](http://subversion.apache.org/) version 1.6 or newer. 
 
 c. [Maven](http://maven.apache.org/) version 3.0 or newer. 

 d.  GitHub's [Git](https://help.github.com/articles/set-up-git/)

## (2) Checking out from GitHub's Repository via SVN Client

a. If you are a developer on the project and have read/write access to the code repository, you can check the code out the code as follows: 
    
> svn co https://github.com/mars-sim/mars-sim-git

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

    svn co --depth empty https://github.com/mars-sim/mars-sim-git.git
    cd mars-sim-git.git
    svn up trunk

Note: step A above only needs to be done once

B. If other developers commit changes recently

i. Get an empty checkout of the branches directory where all of the non-HEAD branches live and making feature branches :

    svn up --depth empty branches

ii. Update the trunk branch, type : 

    svn update

iii. To see what files are different from your local checked-out copy of the project and the subversion repository, type: 
    
    svn status

C. If you want to commit changes 

i. Get an empty checkout of the branches directory where all of the non-HEAD branches live and making feature branches :

    svn up --depth empty branches

ii.  Add new features and bug fixes

iii.  To commit the changes in your local checked-out copy of the project back into the repository, type: 
    
    svn commit -m 'svn commit test 1'

Note: see GH's help on [Support for Subversion clients](https://help.github.com/articles/support-for-subversion-clients/). 

Note : for more information on using subversion, see [Version Control with Subversion](http://svnbook.red-bean.com/en/1.7/). 