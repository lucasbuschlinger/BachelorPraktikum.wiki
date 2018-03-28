## Overview
Using the plugins is done via the OpenDiabetesPluginManager. The manager expects the plugins to be located under **"export/"** and the configuration folders of the plugins under **"properties/"**. Currently, the OpenDiabetesPluginManager is a **singleton**. All available plugins are loaded once at initialization of the PluginManager and get loaded with their default location found under properties/<plugin.id>.properties or copied to that path by the manager itself from the plugin itself (export/<pluginfolder>/<plugin.id>properties). 

## CompatibilityMap
After the plugins are loaded with their default configuration, a compatibility map is computed from the property "compatiblePlugins" which lists all other plugins that are known to be compatible with the plugin. If only plugin "A" lists plugin "B" as compatible, then plugin "B" is also assumed to be compatible with "A". The compatibility info is stored in the compatibilityMap. In order to retrieve a set of plugins that are compatible to a given one, you can use the function getCompatiblePluginIDs. 

## Retrieving plugins
You can retrieve plugins of a specific type with getPluginsOfType, for example OpenDiabetesPlugin (all available plugins), Importer (for all importers), or CSVImporter(for CSVImporters only). There is also a similar function called getPluginIDsOfType which returns the names of the plugins instead. 

## Conversion help
There are also multiple functions that help you convert plugins to their name and vice versa. For example, the function getPluginFromString can be used to get a plugin's class from its name.

## Retrieving the help page of a plugin
Getting the help file of a plugin is decoupled from the plugin itself and managed completely by the PluginManager. You can use getHelpFilePath to get the path to a plugin's help file.