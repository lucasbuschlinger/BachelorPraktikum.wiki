## Overview
Using the plugins is done via the OpenDiabetesPluginManager. The manager expects the plugins located at **"export/"** and the configuration folder of the plugins at **"properties/"**. Currently the OpenDiabetesPluginManager is a **Singleton**. All available plugins are each loaded once at initialization of the PluginManager and get loaded with their default location found under properties/<plugin.id>.properties or copied to that path by the manager itself from the plugin itself (export/<pluginfolder>/<plugin.id>properties). 

## CompatibilityMap
After the plugins are loaded with their default configuration a compatibility map is computed from the property "compatiblePlugins" which lists all other plugins that are known to be compatible with the plugin. If only plugin "A" lists plugin "B" as compatible then plugin "B" is also assumed to be compatible with "A". The compatibility info is stored in the compatibilityMap and a set of compatible plugins for a given one can be retrieved with getCompatiblePluginIDs. 

## Retrieving plugins
One can retrieve plugins of a specific type with getPluginsOfType, for example OpenDiabetesPlugin (all available plugins), Importer (for all importers), or CSVImporter(for CSVImporters only). There is also a similar function that returns the names of the plugins instead, namely getPluginIDsOfType. 

## Conversion help
Also there are a numerous functions that help you to convert plugins to their name and vice versa. 

## Retrieving a helppage for a plugin
Getting the help file of plugins is decoupled from the plugin itself and managed completely in the PluginManager. getHelpFilePath gives you the path to the corresponding help file for a plugin. 