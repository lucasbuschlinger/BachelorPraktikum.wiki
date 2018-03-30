Overview
-----
The CSVFileExporter is an abstract, direct subclass of the [FileExporter](FileExporter) which is a subclass of the [Exporter](Exporter). The purpose of this class is to define functionality used by all CSV based file exporter plugins.

---

Creating a new exporter plugin using the CSVFileExporter
-----
If you want to create your own file based exporter plugin, you can use the CSVFileExporter as a starting point. Your exporter will have to implement:
```java
protected List<VaultEntry> prepareData(List<Object> data)
```

Additionally, note that all plugins have to provide a help.md, <pluginid>.properties and a plugin.properties file.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. Take a look at the other abstract exporter classes in order to determine which one fits your plugin best.

//TODO link to general howto
