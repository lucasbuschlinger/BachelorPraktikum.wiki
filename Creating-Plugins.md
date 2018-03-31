# Boilerplate project

In order to make it easier for you to get into the project and so you don't have to start from scratch, we set up a bootstrap project, which you can use as a starting point for your plugin. The project can be found here: https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial

Make sure to have a look at the [UML diagram](Plugin-hierarchy) of the plugins as well.

***
## Implementing new Importer Plugins
If you want to implement new importer plugins, you have to implement the [Importer](Interfaces#importer) interface, as it is OpenDiabetes' `ExtensionPoint` for import functionality.  
There are already some abstract classes implementing functionality shared by multiple importer plugins:
- The AbstractFileImporter
- The CSVImporter, for importing CSV based data

All abstract importer classes are located [here](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/src/de/opendiabetes/vault/plugin/importer), and it may be useful to check them prior to implementing new importers.

To get started writing your own importer for OpenDiabetes, check out this step by step [tutorial](Creating-an-Importer).

***
## Implementing new Exporter Plugins
If you want to implement new exporter plugins, you have to implement the [Exporter](Interfaces#exporter) interface, as it is OpenDiabetes' `ExtensionPoint` for export functionality.  
As with the importers, there are already some abstract classes implementing functionality shared by multiple plugins:
- The AbstractExporter
- The FileExporter
- The CSVFileExporter, for exporting to CSV based files

All abstract exporter classes are located [here](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/plugins/de/opendiabetes/vault/plugin/exporter), and it may be useful to check them prior to implementing new exporters.

To get started writing your own exporter for OpenDiabetes, check out this step by step [tutorial](Creating-an-Exporter).

## Plugin configuration

Every plugin can provide a configuration file, which can be used by users to modify the behaviour of the plugin. This configuration file needs to be put in the top-level directory of the plugin and needs to be named pluginid.properties, where pluginid is the Plugin ID specified in the plugin.properties file.

The minimum configuration option that every plugin needs to provide is the `compatiblePlugin` option. The value of this option needs to be a comma-separated list of Plugin IDs which represents all plugins that can be used with this plugin. If no other plugins are compatible, the value can just be empty.

## Plugin help page
Each plugin needs a help file which will be displayed in the OpenDiabetes GUI. This help page consists of basic information about the plugin, such as its version, dependencies to other plugins and configuration options.
In order to have a streamlined documentation about plugins you can find a template provided here: 

* [English](Plugin-Help-Page-(English))
* [German](Plugin-Help-Page-(German))


## Creating plugins of other types
At some point you may want to create a new plugin type that is not a subclass of Importers/Exporters/Interpreters. 
In this case, please check out the corresponding [Wiki page](Creating-plugins-of-other-types), which explains [PF4J](https://github.com/decebals/pf4j)'s plugin system and how it is used in OpenDiabetes.