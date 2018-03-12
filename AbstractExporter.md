Overview
-----
Version 0.0.1  
Classification: Exporter


The AbstractExporter is the most abstract exporter class of the OpenDiabetes project. At the moment, all other abstract exporter classes as well as most of the actual exporter plugins inherit from this class. It is also a subclass of [AbstractPlugin](AbstractPlugin).  
The AbstractExporter declares two functions needed by most of the exporters: writeToFile and prepareData. 
Furthermore, it implements the Exporter interface which specifies two more functions needed by all exporters: setEntries and exportDataToFile.

---

Creating a new exporter plugin using the AbstractExporter
-----
In order to create your own exporter plugin you need to adhere to the above-mentioned structure. Specifically, every exporter plugin needs to:

* implement the [Exporter](Exporter) interface
* provide an implementation for the functions setEntries(List<?> entries) and exportDataToFile(String filepath, List<VaultEntry> data)
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your exporter plugin in its .properties file by adding more options.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. Take a look at the other abstract exporter classes in order to determine which one fits your plugin best:

* **AbstractExporter**
* [FileExporter](FileExporter)
* [CSVFileExporter](CSVFileExporter)
* [VaultExporter](VaultExporter)