Overview
-----
The AbstractFileImporter is an abstract importer class and a subclass of [AbstractPlugin](AbstractPlugin).  
It declares two functions needed during the import, namely: 
```java
 protected abstract List<VaultEntry> processImport(InputStream fileInputStream, String filenameForLogging);
```

Furthermore, it implements the [FileImporter](FileImporter) interface which specifies another function needed by all file importers: 
```java
 List<VaultEntry> importData(String filePath);
``` 
The purpose of this class is to define functionality needed by all kinds of file importers.

---

Creating a new importer plugin using the AbstractFileImporter
-----
If you want to create your own file based importer plugin, you can use the AbstractFileImporter as a starting point. Your importer will have to implement:
```java
protected List<VaultEntry> processImport(InputStream fileInputStream, String filenameForLogging);
protected boolean loadPluginSpecificConfiguration(Properties configuration);
```

Additionally, note that all plugins have to provide a [help.md](Plugin-Help-Page-(english)), <pluginid>.properties and a plugin.properties file.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured (See [Creating an Importer](Creating-an-Importer)). Take a look at the other abstract importer classes in order to determine which one fits your plugin best. 

