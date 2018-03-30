# Boilerplate project

In order to make it easier for you and you don't have to start from scratch we setup a bootstrap project which you can use as a starting point for your plugin. The project can be found here: https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial


# Basics
As defined by [PF4J](https://github.com/decebals/pf4j) the important parts for plugins are  
a) `ExtensionPoint`  
b) `Extension`  
An `ExtensionPoint`defines the hook of the plugin to hang onto. This is a 1-n relation, so there can be an endless amount of plugins defined to a single ExtensionPoint. Extension points usually are either a Java Interface or an abstract Java Class which defines the base functionality shared and subsequently implemented by all plugins of that type.

When using an Interface as an Extension Point the code has to look something like this:  
```
public interface Magic extends ExtensionPoint {
    
   // You may declare any number of methods/functions in here,
       but bear in mind that these have to be implemented in ALL of this type.

   public void setVariable(Object variable);
   public Object getVariable();
}
```
Similarly, it looks like this when declaring an abstract Class as an Extension Point:
```
public abstract class Magic extends ExtensionPoint {

   // Again, you may declare and define any number of methods/functions in here,
       but bear in mind that these have to be implemented in ALL of this type.

   private int magicNumber;

   public void setMagicNumber(int n) {
      this.magicNumber = n;
   }
   public int getMagicNumber() {
      return this.magicNumber;
   }

   public abstract int square();
   public abstract double root();
}
```

Now that the definition of `ExtensionPoint`s is out of the way, let's look at the actual implementation of plugins:  
At this step it does not matter, whether the ExtensionPoint was declared as an Interface or an abstract Class.  
We still are obliged to follow PF4Js definitions, which makes it necessary to wrap the implementation inside an extension of the `Plugin` class, which will then look like that:
```
public class MagicPlugin extends Plugin {
   
   // The constructor which is used by the framework to instantiate the plugin.
       It has to match the super's, for more info see PF4
   public MagicPlugin(final PluginWrapper wrapper) {
      super(wrapper);
   }

   // Now this is where the actual implementation of the plugin follows
        This class has to implement/inherit the Interface/abstract class defined as ExtensionPoint
        or inherit any class doing that.
   @Extension
   public static class MagicPluginImplementation extends Magic {
      public int square() {
         ...
      }
      public double root() {
         ...
      }
   }
}
```
Be aware that only methods declared in the Interface/abstract Class will be accessible when loading the plugin as the specific implementation details cannot be known in advance.

In order for our [ant build script](Building-(Ant-Targets)) to find the plugin there has to be a `plugin.properties` in every package implementing an actual plugin. This file is used by the PF4J `PluginManager` and with it by the `PluginClassLoader` to find the class containing the implemented plugin.  
Thus any package containing an implementation of a plugin has to look like this:
```
package
-- package holding the implementation
---- help.md
---- PluginImplementation.java
---- <pluginid>.properties
---- plugin.properties

```

Note that this structure is introduced solely by our build script and is independent of the plugin structure needed by the underlying PF4J implementation. 

The most important contents of the plugins.properties file are the plugin's name(ID), location of the class, its dependencies to other plugins, developer of the plugin and its version. It will then look like this (at the example of the above MagicPlugin):
```
plugin.class=de.opendiabetes.plugin.MagicPlugin
plugin.dependencies=
plugin.id=MagicPlugin
plugin.provider=OpenDiabetes
plugin.version=1.0.0
```
***
## Implementing new Importer Plugins
If you want to implement new importer plugins you have to implement the [Importer Interface](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/Importer.java) as it is OpenDiabetes' `ExtensionPoint` for import functionality.  
There are already some abstract classes implementing functionality shared by multiple importer plugins:
- The [AbstractFileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/importer/fileimporter/AbstractFileImporter.java)
- The [FileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/importer/fileimporter/FileImporter.java)
- The [CSVImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/importer/fileimporter/CSVImporter.java), for importing CSV based data

It may be useful to check them prior to implementing new plugins.

Regardless of whether you choose to use any of the already implemented functionality or not, it is absolutely mandatory to adhere to the plugins structure. This means that any plugin for importing data belongs inside of the [...plugin.importer](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/plugins/de/opendiabetes/vault/plugin/importer) package and **must** be placed there.
To get started writing your own Importer for OpenDiabetes check out this step by step [tutorial](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Creating-your-own-Importer).
_//**TODO:** plugins must not be places in this package, do they? They only have to implement the Importer Interface. But is it recommended to do so to use the abstract classes._
***
## Implementing new Exporter Plugins
If you want to implement new exporter plugins you have to implement the [Exporter Interface](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/exporter/Exporter.java) as it is OpenDiabetes' `ExtensionPoint` for export functionality.  
As with the importers there are already some abstract classes implementing functionality shared by multiple plugins:
- The [AbstractExporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/exporter/AbstractExporter.java)
- The [FileExporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/exporter/FileExporter.java)
- The [CSVFileExporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/plugins/de/opendiabetes/vault/plugin/exporter/CSVFileExporter.java), for exporting to CSV based files

And again, as with the importers, it is absolutely mandatory to adhere to the plugin structure. This means that any plugin for exporting data belongs inside of the [...plugin.exporter](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/plugins/de/opendiabetes/vault/plugin/exporter) package and **must** be placed there. 


## Plugin Help page
Each plugin needs a help file which will be displayed in the OpenDiabetes GUI. This help page consists of basic information about the plugin for example the version, dependencies to other plugins and configuration options.
In order to have a streamlined documentation about plugins you can find a template provided here: 

* [English](Plugin-Help-Page-(english))
* [German](Plugin-Help-Page-(german))