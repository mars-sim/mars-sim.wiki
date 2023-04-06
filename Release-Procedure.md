
# Release Procedure

`Revised : 06 Apr 2023`


This describes the procedure to follow to create a release in terms of a number of phases.

## Pre-Release Phase
This phase focuses on preparing the code base for release.

 1. Update the pom.xml files and remove the `pre` prefix from the project version.
 2. Update the UI documentation with the expected release date.
 3. Copy the contents of the `whatsnew.html` file to the `version_history.html` file and `CHANGELOG_X.X.X.md` for the new release.
 4. Commit the changes.
  
The location of the aforementioned html or md files are at :

 - `mars-sim/CHANGELOG_X.X.X.md`
 - `mars-sim/mars-sim-ui/../src/main/resources/docs/help/version_history.html`
 - `mars-sim/mars-sim-ui/../src/main/resources/docs/help/whatsnew.html`

## Release Phase
This involves creating the release in GitHub and ensuring the code base is properly tagged.

1. Go to [GitHub Release page](https://github.com/mars-sim/mars-sim/releases).
2. Click the button `Draft a new release` on the top right to create a new page with a new title called *vX.X.X*. e.g. *v3.5.0*
3. Click `Choose a tag` and create a brand new tag (say, v3.5.0).
4. Click `Target: ...` and choose the correct the source code of a branch (e.g. Master branch) for that release.
3. Compile the JAR files in maven.
4. Upload and attach the relevant JAR files to the newly created release page.


## Post-Release Phase
If the previous release was not a bug fix then the numbering needs advancing.
 
The Post release phase is about preparing the code base for a new phase of development for the next release version, namely, *Y*. 

Initially this next version should be called *pre-Y*. 

> e.g. if *3.5.0* has just been published, assign the next version as *pre-3.6.0*.

The detailed steps are as follows : 
1. Update the `pom.xml` files to reference the new project version, *pre-Y*.
2. Reset the `whatsnew.html` file in the UI documentation to the next version by adding a placeholder for *pre-Y*.
3. Commit the changes to the code base.
