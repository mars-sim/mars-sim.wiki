# Interactive Help

`Updated 18 May 2018`

Initially, we set to add dynamically-generated pages to the inline help tool. This would include lists of parts, resources, manufacturing processes, buildings, etc. The lists would include hyperlinked names of subjects that would link to pages with information on the subject. 

For example, there would be a page with a list of all resources in the simulation. The user could click on a resource name and this would link to a page about the resource, with links to all manufacturing processes that use or produce that resource. These lists would be dynamically generated from information provided by the running simulation, which will have been read from the config files when then simulation started. So if a new resource is added to the resources.xml config file and a new simulation is started, the resource should show up in the inline help resource list.

The hope is that this will be a useful tool for users so that he doesn't have to browse through the XML config files with a text editor to find information about resources, parts, manufacturing processes, buildings, etc.

Beginning v3.05, we created java class to generate html help pages for vehicles, resources, parts and manufacturing processes, functioning as proposed above. 

In v3.07, we switched to JavaFX and rebuild the Help Browser to become html5 compliant. Since the CSS styling does not work well under JavaFX's WebEngine, we have yet taken advantage of the power of CSS. 

This will dramatically lower the learning curve for users so that they don't have to "look under the hood", so to speak.

Suggestions: 

1. Add more tooltips to explain what some of the parameters mean.

2. Embed pictures, artwork, diagrams, formulas, etc. in those html help pages.

3. Find an existing java tool that allows integrating hyperlink text into any JavaFX's UI elements. Thus, by clicking on a link, it will pop up the help page for that particular panel or menu.

Feel free to add more ideas to this page or add to its discussion.