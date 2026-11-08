# Release Procedure

`Revised : 26 August 2024`

This describes the procedure to follow to create a release in terms of a number of phases.

## Pre-Release Phase
This phase focuses on preparing the code base for release.
 1. Check the pom.xml files has the correct project version; `mars-sim/mars-sim-tools/src/main/resources/docs/help/version_history.html`
 2. Edit the content of the `version_history.html` for the new release.
 3. Commit the changes.

## Release Phase
This involves creating the release in GitHub and ensuring the code has been checked to the target branch; this would be master for a main release or a bugfix branch for a bugfix.

1. In the GitHub site manually run the GitHub Action *Create Release* which will the compile the code and then create a release, including a tag. The release number is extracted from the Maven POM. Make sure the correct branch is selected.
2. Go to the GitHub Releases page and there will be a new draft release matching the tag name. Check the release including artifacts and update the notes if required. It is suggested to take the changes from the version_history.html file above and copy the new features section into Release Notes section; be aware the list needs converting to markdown format.
3. Download the distribution ZIP and install it locally to test.
4. Select the checkbox to create a Discussion
5. Upload the MSI installer file created; see [Create MSI](#Create-MSI-installation)
5. Once satisfied, publish the release so that it becomes an official public release.

### Create MSI installation
The MSI file can only be created on a Windows platform.

1. Use git to checkout the version associated to the release tag from above
2. Run Maven `mvn -P installer package`
3. In the `mars-sim-installer/target/pkgs` folder rename the file to remove the space character. This is due to restrictions in the naming conventions of the `jpackage` tool.
    `Mars Sim-X.Y.msi` -> `MarsSim-X.Y.msi`
4. Run the MSI and test the installation.

Note the above process can be executed for Mac & Linux as well to crfeate OS specific installation files.

## Post-Release Phase
If the previous release was not a bug fix then the numbering needs advancing.
 
The post release phase is about preparing the code base for a next new phase of development for a next release version, namely, *X.Y*. 

The detailed steps are as follows : 
1. The definition page on the external website should always be updated when a new release is created; see see [Update Website](#Update-Website) 
2. Update the `pom.xml` files to reference the new project version, *X.Y*.
3. Update the `version_history.html` file to the next version by replacing with *X.Y* and a new date.
4. Commit the changes to the code base and master branch

### Update Website
The external website contains all the major configuration items in a HTML format to allow readers to browse the site [Definitions](https://marssim.space/docs/definitions/). The definition pages are generated from the mars sim code base using the `HelpGenerator` tool. These create a large number of Hugo source files that will be rendered into HTML by a Hugo server.
To run this and update the pages:
1. Ensure the tools are built `mvn install`
2. Identify the target output directory for the generated Hubo files. Idealy this should be directly into a Git clone of the mars sim Wiki repo.
3. Generate the Hgo files `mvn compile exec:java -pl mars-sim-tools -Dexec.mainClass="com.mars_sim.tools.helpgenerator.HelpRunner" -Dexec.args="-style hugo -output <output-dir>"`

