# Adding a New Entity to Help generator

The help genertor framework converts selected configuration entities into help pages. These pages support the in-game help browser and the web site. 

The type generator uses the [Mustache](https://mustache.github.io/) templating engine to convert an configuration entity into a details help pages well as an index page of all entities. It achieves this by using a typed dedicated ```TypeGenerator``` subclass. The generator create a map of properties called a scope that is past to the template to be evaluated. The Mustache engine uses the properties to convert the template file into a final file.

The ```HelpContext``` class provides the context of the generation process with access to the the appropriate template set and cached state.

To add a new entity involves a number of steps
- Create a ```TypeGenerator``` class
- Create detail templates one for each layout
- Update unit test

## Create Type Generator

The majority of the functionality is provided by the ```TypeGenerator``` base class. Create a new ```TypeGenerator<T>``` subclass for the new type class T that has a constructor taking a ```HelpContext``` instance. Define a unique value for the static ```TYPE_NAME``` attribute, this must be a single word with no punctuation. This is important as it is the main driving property. In the super method also provide a readable name (singular) and description. The latter is used in the index page.

If the entity can be changed by the Scenario Editor then use the ```setChangedEditor``` method in the constructor.

Implement the 2 abstract methods:
- ```getEntityName``` extract a name from an instance of type T
- ```getEntities``` provides a list of Entity. The configuration should be accessed by the ```getParent``` method.

Optionally define a ```addEntityProperties``` if there extra properties needed for the template. This could be used to hold reference to supporting or dependent object as well as transformed lists. Look at ```VehicleGenerator``` for an example.

### Register new Generator

All generators must be registered in the ```HelpContext``` class. Add the generator type name to the of name list. Also add the new generator to the factory method, ```getGenerator```.

### Index Grouper

By default the ```TypeGenerator``` create an index page with a flat sorted list of entities. If the entity could be categoriseed by an attrbitue then a 'Group' can be defined. This is a Java Function that takes ```<T>``` and extract a ```String``` value that represents the category. The Resource Generator provides an example that categories resoruces by this state, e.g. Gas, Liquid or Solid.

## Create templates

### Scope

The template takes the scope and creates a final file in the correct format. There are 2 layouts:
- html-help for the in game html help viewer
- jekyll used to create Markdown format files to be used by the Jekyll based web site

The generator by default adds properties to the scope:

- \<type-name\> - Reference to the instance of T being rendered, e.g. this is called equipment for _equipment_ template.
- type.title - Name of the type T
- typefolder - Folder location of entities of the same type. This is used for links.
- \<type-name\>folder - There is one property per registered type pointing to the location based on the TYPE_NAME, e.g. for Vehicle it is _vehiclefolder_

Others can be added via the add entity properties method.

### Details template

Each entity must have a \<type-name\>-detail.mustache file in each layout. It take the properties in the scope and converts to a final file. These can use all the Mustache techniques such as conditional & loop controls as will as sub-templates. The advised approach to to copy one of the existing details pages as a starting point, the crew-details.mustache is a good simple example.

Generally all details have a _Characteristics_ section and then a number of sections showing various secondardy properties.

## Testing

As the help generator is executed on demand in the simulation it needs testing before hand.

### Unit Test

The Unit test will automatically test any registered generator that is runs without error with the _html-help_ format. However, it's adviasable to add a new case to the class for the new type. This case should run the new generator for a specific instance and check that the relevant sections have been created in the output file.

### Command line Runner

There is also a command line runner class called ```HelpRunner``` that take 3 arguments. It can be used to run specific types:

- scope - A comma separated listed of entities to generate or _all_ for everything.
- style - Name of the template style to use
- output - Directory to hold generated files/folders.

When running the runner, the generated files can be viewed with any editor.

## Updating the Web Site

The markdown files can be viewed on the file system but running in Jekyll will shown how the content looks to the user.  To achieved this have:

- mars-sim web repo checkout locally
- Jekyll installed locally [Jekyll installation]()

Execute the runner with the Jekyll style and a scope of all. Set the output directory to be the docs folder within the web site git repo.

```
% java ......HelpRunner -scope all -style jekyll -output <web site repo>/docs/entities
```

Run Jekyll from the root of the web site repo and this will open a localhost web site where the draft web site can be viewed.

If the content looks acceptable the new file can be committed.

```
% git add .
% git commit
```
