
# Release Procedure

`Revised : 06 Apr 2023`

  

This describes the procedure to follow to create a release in terms of a number of Phases.
The UI documentation mentioned below refers to:

 - `src/main/resources/docs/help/whatsnew.html`
 - `src/main/resources/docs/help/version_history.html`

## PreRelease Phase
This phase focuses on preparing the code base for release.

 1. Update the pom.xml files and remove the `pre` prefix from the project version.
 2. Update the UI documentation with the expected release date.
 3. Copy the contents of the What's new file to the version history file as the new release.
 4. Commit the changes.
  

## Release Phase
This involves creating the release in GitHub ensuring the code base is tagged.

1. Create the release in GitHub for the version *X*.
2. Check that the source code has been tagged.
3. Compile the JARs files and attached it to the GitHub Release page.


## Post Release Phase
If the previous release was not a bug fix then the numbering needs advancing.
 
The Post release phase is about preparing code base for a new phase of development for version *Y*. Initially the version is called *pre-Y*.


1. Update the `pom.xml` files to reference the new project version, *pre-Y*.
2. Reset the What's new file in the UI documentation to a placeholder for the next release.
3. The version history file should already contain the previous release details.
4. Commit the changes.