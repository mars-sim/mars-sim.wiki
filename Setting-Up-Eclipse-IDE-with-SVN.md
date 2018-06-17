# Setting Up Eclipse IDE with SVN
`Revised : 17 Jun 2018`

This section explains how to configure and check out the Mars Simulation Project in the Eclipse IDE using SVN client.

You need the following tools and/or plugins: 

  * Eclipse IDE for Java Developers (or Java EE Developers or SDK) version 4.5.x/4.6.x/4.7.x/4.8.x
  * [Maven Integration for Eclipse](http://www.eclipse.org/m2e/). This is known as [m2e Eclipse Plug-in](http://download.eclipse.org/technology/m2e/releases).
  * Subclipse or Subversive Team Provider (for SVN access)

> Note 1: you do NOT need to install Maven separately in your machine. Eclipse plug-in m2e will suffice.

(i). If you prefer Subclipse plug-in providing support for Subversion, see
* http://subclipse.tigris.org/ 
* https://dl.bintray.com/subclipse/releases/subclipse/latest/

(ii). If you prefer Subversive Team Provider instead of Subclipse, see http://www.eclipse.org/subversive/
* version 4.0 uses SVN Kit 1.9.x : https://dl.bintray.com/subclipse/archive/release/1.12.x/ 
OR 
* version 3.0 uses SVN Kit 1.8 : http://eclipse.tmatesoft.com/svnkit/1.8.x/

> Note 1: Subversive Team Provider make use of SVN Kit (https://en.wikipedia.org/wiki/SVNKit). Subclipse may use either JavaHL or SVN Kit.

> Note 2: e(fx)clipse 2.4.x (http://downloads.efxclipse.bestsolution.at/downloads/nightly/sdk/) has Subclipse/SVNKit and m2e already pre-installed and may save a lot of hassle in setting things up for Java developer.


## Step-by-Step Instructions

### (A.) Setup Method  

#### APPROACH 1 (the quickest)

We highly recommend using e(fx)clipse with subclipse and m2eclipse already pre-installed to save time without having to trudge through tedious steps presented in Approach 2 & 3.

 1. Go to <http://downloads.efxclipse.bestsolution.at/downloads/nightly/sdk/> and download the platform OS version of your choice. For Windows OS, you may want to download "eclipse-SDK-4.7.1-win32-x86_64-distro-3.1.0-SNAPSHOT.zip".

 2. Unzip to a desired directory in your hard drive. Click eclipse.exe to start e(fx)clipse. Define the location of your workspace.

> Note 3: As in any customized version of eclipse that is tailored to a specific development environment, certain features may have been disabled. For instance, the Eclipse Marketplace is NOT available in e(fx)clipse.

 
#### APPROACH 2
 
 1. Download your preferred Eclipse package for your platform at https://www.eclipse.org/downloads/. "Eclipse IDE for Java Developers" is the most lightweight package. However you may prefer "Eclipse IDE for Java EE Developers" instead as it comes with m2e and Web Tools preinstalled. In this case, you only need to install Subclipse.
  
 2. Unzip to a desired directory in your hard drive. Click eclipse.exe to start eclipse. Define the location of your workspace.
 
 3. At the top menu, choose "Help", "Install New Software" to manually install the needed plugins software
 

    ![Install](https://github.com/mars-sim/mars-sim/wiki/images/install.png)   

 
 4. Type in the following 2 urls at the textfield "Work with:" and click Add to look for these 2 required items
     
  ![Workwith](https://github.com/mars-sim/mars-sim/wiki/images/Workwith.png)   
    
 a. Subclipse: https://dl.bintray.com/subclipse/releases/subclipse/latest/ or http://subclipse.tigris.org/update_1.12.x
        
> Note 4: you may prefer to go to https://github.com/subclipse/subclipse/wiki to look for the most current version or the version of your choice.
        
  ![subclipse](https://github.com/mars-sim/mars-sim/wiki/images/subclipse.png)
    
 b. Maven Integration for Eclipse (m2e): http://download.eclipse.org/technology/m2e/releases/1.7/ (already pre-installed if you use Eclipse IDE for Java EE Developers)
        
> Note 5: you may prefer to go to http://download.eclipse.org/technology/m2e/releases/ to look for the most current version or the version of your choice.
        
  ![m2e170](https://github.com/mars-sim/mars-sim/wiki/images/m2e170.png)

> Note 6: For each software, the update manager calculates its dependencies and offers you a list of features to install. Depending on your eclipse setup, when installing Subclipse, some other components of subversion may be required. Select the needed item and click the 'Next >' button.

#### APPROACH 3

1. Download your preferred Eclipse package for your platform at https://www.eclipse.org/downloads/. Unzip to a desired directory in your hard drive. Click eclipse.exe to start eclipse. Define the location of your workspace.
  
2. At the top menu, choose "Help" and "Eclipse Marketplace".
  
3. In Eclipse Marketplace, look for Subclipse 1.10.13 and Maven Integration for Eclipse 1.5 and click install 

 ![subclipse11013Marketplace](https://github.com/mars-sim/mars-sim/wiki/images/m2e170.png)

 ![m2eMarketplace](https://github.com/mars-sim/mars-sim/wiki/images/m2eMarketplace.png) 
 
4. If you want to install "Subversive - SVN Team Provider 3.0.0", instead of Subclipse, you may have to experiment with choosing a compatible subversive connector to make it work. 
  ![SVN300Marketplace](https://github.com/mars-sim/mars-sim/wiki/images/SVN300Marketplace.png)
  

## (B). Obtaining the Codes

Regardless the approach you have selected above, you will need to check out mars-sim in SVN and import its mavenized version:

 1. At the top menu, choose "Window", "Perspective", "Open Perspective", "Other" and choose "SVN Repository Exploring" in order to open up a SVN Repositories side panel. 
 2. Click the icon button with tooltip showing "Add SVN Repository". In the dialog box, at the "Url" textfield, type in
      `https://github.com/mars-sim/mars-sim.git`

 > Note 7: the Old SF SVN repo at https://svn.code.sf.net/p/mars-sim/code will be closed. Please switch to GH's repo at https://github.com/mars-sim/mars-sim.git.
 3. Click on right arrow head to open up the repository. Click on "trunk". Highlight "mars-sim". Right-click "mars-sim" to open a pop-up menu. Choose "Checkout" and click Finish to proceed.
 4. Look for Java or Java EE Perspective under Window, Choose Perspective > Open Perspective > Other. In the popup panel called "Open Perspective", choose Java (default) to open the Project/Package Explorer.
  ![Other](https://github.com/mars-sim/mars-sim/wiki/images/Other.png)   
  ![JavaPerspective](https://github.com/mars-sim/mars-sim/wiki/images/JavaPerspective.png) 
 5. Now you should see "mars-sim[trunk/mars-sim]" right under the word Project/Package Explorer. 
  ![PackageExplorer](https://github.com/mars-sim/mars-sim/wiki/images/PackageExplorer.png) 
 6. Because mars-sim is a multi-module mavenized project, you will have to import Existing Maven Modules into Eclipse. In the Project/Package Explorer, right click "mars-sim". In the pop-up menu, choose "Import".
  ![import](https://github.com/mars-sim/mars-sim/wiki/images/import.png) 
 7. In the dialog, click to open Maven, choose "Existing Maven Projects" within. Click Next. 
 ![ExistingMavenProjects](https://github.com/mars-sim/mars-sim/wiki/images/ExistingMavenProjects.png)
 8. Now your dialog should look like the following screenshot. Click Finish to process with the import
  ![RootDirectory](https://github.com/mars-sim/mars-sim/wiki/images/RootDirectory.png)
 9. Your Package Explorer should now have all five modules loaded, in addition to the initial "mars-sim[trunk/mars-sim]" that you previously checked out from SVN. 
 10. Finally, you are done with the setup. To run mars-sim in eclipse, open the "mar-sim-main" module and right click on "MarsProjectFX new.launch" and choose "Run As", "1 MarsProjectFX new" and proceed. Viola! you are running mars-sim in eclipse.
 
> Note 9: "MarsProjectFX new.launch" is simply an eclipse configuration launcher. Running it will simply add the "-new" argument/switch when running the main() in MarsProjectFX.java.
    
> Note 10: MarsProjectFX.java should NOT be run by itself because it requires the use of arguments to be executed properly.
    
> Note 11: If you compile mars-sim under maven, MarsProjectStarter.java will be executed. Eclipse launcher is NOT needed as  entry point of running mar-sim. In this case, go to C:\...\workspace\mars-sim\mars-sim-main\target\ and run the compiled jar file by double clicking it or run "java -jar ___.jar" in the command console to start mars-sim.
    
 ![MarsProjectFXnewlaunch](https://github.com/mars-sim/mars-sim/wiki/images/MarsProjectFXnewlaunch.png)    


## (C). Setting up Java Build Path 

On each maven submodule, make sure that the `JRE System Library` is set to at least `JavaSE-9` or above, if not, mars-sim will not compile.

To change the build path's library to JavaSE-9 or above in each submodule (such as mars-sim-core) in the `Package Explorer`, 

1. Click the arrowhead in front of the name of the submodule to expand its content.

2. Click on `JRE System Library [JavaSE-1.8]` to highlight it.

3. Right-click to pop up a panel, choose `Properties`.

4. In `Properties` | `Java Build Path` | `Libraries` tab | `Modulepath`,
   click on the arrowhead to expand in order to see which version of `JRE System Library [JavaSE-__]` is in use.
   
5. If it's `JRE System Library [JavaSE-1.8]` or `JRE System Library [JavaSE-9.0]`, click on `Edit...` button on the right side panel. It will open up a new window so that you may change the `Execution environment:` into your targeted JDK version, for instance, `JavaSE-10 (jdk-10.0.1)`


## (D). Building mars-sim for distribution

a. From Eclipse's Menu, Choose `Run | Run Configurations` to open a new window panel.

b. In the `Main` tab, below `Base directory` , type `${workspace_loc:/mars-sim}` in the empty textfield.

c. On the right of `Goals`, type `clean package install` in the empty textfield.

d. In the `JRE` tab, below the `Runtime JRE`, choose the target version of jdk that you will use to compile.

e. Click `Run` when done.

