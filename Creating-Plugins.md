# Boilerplate project

In order to make it easier for you and you don't have to start from scratch we setup a bootstrap project which you can use as a starting point for your plugin. The project can be found here: https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial

Make sure to have a look on the [uml diagram](Plugin-hierarchy) of the plugins as well.

***
## Implementing new Importer Plugins
If you want to implement new importer plugins you have to implement the [Importer Interface](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/Importer.java) as it is OpenDiabetes' `ExtensionPoint` for import functionality.  
There are already some abstract classes implementing functionality shared by multiple importer plugins:
- The AbstractFileImporter
- The FileImporter
- The CSVImporter, for importing CSV based data
- The CrawlerImporter

All abstract importer classes are located [here](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/src/de/opendiabetes/vault/plugin/importer), it may be useful to check them prior to implementing new plugins.

To get started writing your own Importer for OpenDiabetes check out this step by step [tutorial](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Creating-your-own-Importer).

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


## Creating plugins of other types
At some point you may want to create a new plugin type that is not a subclass of Importers/Exporters/Interpreters. 
For this case please checkout the corresponding [Wiki page](Creating-plugins-of-other-types) where [PF4J](https://github.com/decebals/pf4j)'s plugin  system is explained and how it is used in OpenDiabetes.