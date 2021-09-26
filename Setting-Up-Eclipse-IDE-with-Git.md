# Setting Up Eclipse IDE with Git
`Revised : 25 Sep 2021`

This section explains how to configure and check out the Mars Simulation Project in the Eclipse IDE using Git.

## (A). Install the following tools and/or plugins:

1. Eclipse IDE for Java Developers version 

> NOTE : As of build 6193, Eclipse Java IDE's latest version 2021-09 (4.21.0) is known to work well for developing mars-sim.

It is highly recommended to download the eclipse installer [here](https://www.eclipse.org/downloads/). Once downloaded, run it and chose "Eclipse IDE for java Developers" will suffice. The Eclipse Marketplace and the Git plug-in would come in pre-installed. 

For your reference, see [a listing of SDK version of Eclipse IDE](http://download.eclipse.org/eclipse/downloads/).

> Warning : the SDK version of Eclipse IDE does NOT include Eclipse Marketplace. Only the regular version Eclipse IDE has built-in Eclipse Marketplace.

2. [Maven Integration for Eclipse](http://www.eclipse.org/m2e/) 

This is known as [m2e Eclipse Plug-in](http://download.eclipse.org/technology/m2e/releases). Alternatively, check out [EGit Eclipse Plug-in](http://www.eclipse.org/egit/). See [details](http://download.eclipse.org/egit/updates).

> Note 1: you do NOT need to install Maven separately in your machine. Eclipse plug-in m2e will suffice.

## (B). Clone the mars-sim repo in Github

1. Go to `https://github.com/mars-sim/mars-sim` 

2. Click on `Fork` button (on the top right corner of the GitHub page) to clone the mars-sim repo 

> Note : this will save a copy of the repo on your GitHub account, assuming you already have one

3. In your own GitHub page's mars-sim repo, hit Ctrl+A to select the entire URL and hit Ctrl+C to copy the URL into the keyboard buffer. 

## (C). Set up Git in Eclipse IDE

1. Open Menu's `Window | Perspective | Open Perspective | Other...`

2. Highlight `Git` and Click `Open` Button 

3. At `Git Repositories` Tab, click on `Clone a Git repository`

4. If you have already copied the URL of your own mars-sim repo onto the keyboard buffer as in step B3 above, it will automatically populate pertinent info for each input field and you may skip 5a-5d below.

5a. In `URI`, type in the url of your GitHub's account's mars-sim repo that you have just forked (e.g. `https://github.com/[userid]/mars-sim`)

5b. In `Host`, type in `github.com`

5c. In `Repository path`, type in `[userid]/mars-sim`

5d. Under `Authentication`, type in your GitHub userid (or email) and password 

6. Click `Next` button

7. Check the `master` branch (and do UNCHECK all other branches)

8. In `Directory`, Type in the desired name of the folder that you want to save the cloned mars-sim file (e.g. `D:\eclipse\4.8\git\mars-sim`)

9. Click `Finish` button

10. In `Git Repositories` Tab, under `mars-sim[master]` repo, click open the triangle on the left of `Working Tree` to see a list of files and folder, including the 7 maven sub-modules for mars-sim.

11. Right-click `Working Tree` and highlight `Import Projects`

12. In the window panel just popped up, click `Finish` to begin importing all the files and submodules

Now, switch back to the Java Perspective and you are ready to code !

Eclipse IDE has a fully menu-driven interface for committing changes into your git repo. Google to learn more on how to use it. 

Alternatively, you may install Git separately on your machine and follow the similar steps for checking out the mars-sim repo as in the [Setting Up Command Line Environment using Git page](https://github.com/mars-sim/mars-sim/wiki/Setting-Up-Command-Line-Environment-using-Git). 

## (D). Install Kotlin Plugin 

1. The support for kotlin has been added in mars-sim as a future proof effort. For now the kotlin source codes have been commented out and NOT in use until further notice.

2. There are two options for adding kotlin in mars-sim : 
a. Install [Kotlin Plugin for Eclipse](https://marketplace.eclipse.org/content/kotlin-plugin-eclipse) via Eclipse Marketplace 
b. Follow the step-by-step [instructions](https://kotlinlang.org/docs/tutorials/getting-started-eclipse.html) using traditional method for manually installing the plugin.

> Note 1: the official IntelliJ kotlin plug-in is reportedly buggy. See the [comments](https://marketplace.eclipse.org/content/kotlin-plugin-eclipse)  on the Reviews section. If not being configured correctly in Eclipse, the kotlin src files will be reported as an error (also a red crossmark on the mars-sim-core submodule) in Eclipse.  

> Note 2: instead of using the official plugin, use this [enhanced plug-in](https://github.com/bvfalcon/kotlin-eclipse-2021) that has resolved a number of bugs by adding this [update site URL](https://s3.eu-central-1.amazonaws.com/github.bvfalcon/kotlin-eclipse/eclipse-releases/2021-06/) in Eclipse's 
Help -> Install New Software...

3. Future kotlin plugin may require changing the xml commands in mars-sim's multi-maven's main folder's pom.xml. Please refer to this [kotlin reference](https://kotlinlang.org/docs/reference/using-maven.html) page for further detail.

## (E). Setting up Java Build Path 

On each maven submodule, make sure that the `JRE System Library` is set to at least `JavaSE-11` or above, if not, mars-sim will not compile.

To change the build path's library to JavaSE-11 or above in each submodule (such as mars-sim-core) in the `Package Explorer`, 

1. Click the arrowhead in front of the name of the submodule to expand its content.

2. Click on `JRE System Library [JavaSE-11]` to highlight it.

3. Right-click to pop up a panel, choose `Properties`.

4. In `Properties` | `Java Build Path` | `Libraries` tab | `Modulepath`,
   click on the arrowhead to expand in order to see which version of `JRE System Library [JavaSE-__]` is in use.
   
5. If it's `JRE System Library [JavaSE-11]`, click on `Edit...` button on the right side panel. It will open up a new window so that you may change the `Execution environment:` into your targeted JDK version, e.g., `JavaSE-11 (jdk-11.0.3)`


## (F). Building mars-sim for distribution

1. From Eclipse's Menu, Choose `Run | Run Configurations` to open a new window panel.

2. In the `Main` tab, below `Base directory` , type `${workspace_loc:/mars-sim}` in the empty textfield.

3. On the right of `Goals`, type `clean kotlin:compile package install` in the empty textfield.

4. In the `JRE` tab, below the `Runtime JRE`, choose the target version of jdk that you will use to compile.

5. Click `Run` when done.



