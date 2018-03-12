Overview
-----
Version 0.0.1  
Classification: Exporter

The FileExporter is an abstract subclass of the [AbstractExporter](AbstractExporter). The FileExporter provides an implementation for some of the functions which it inherits from the AbstractExporter, namely: exportDataToFile, writeToFile and prepareData.  
The purpose of this class is to define functionality used by all file exporter plugins.

---

Creating a new exporter plugin using the FileExporter
-----
In order to create your own exporter plugin you need to adhere to the plugin structure. Specifically, every exporter plugin needs to:

* implement the [Exporter](Exporter) interface
* provide an implementation for the functions setEntries(List<?> entries) and exportDataToFile(String filepath, List<VaultEntry> data)
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties. file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your exporter plugin in its .properties file by adding more options.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. Take a look at the other abstract exporter classes in order to determine which one fits your plugin best:

* [AbstractExporter](AbstractExporter)
* **FileExporter**
* [CSVFileExporter](CSVFileExporter)
* [VaultExporter](VaultExporter)
