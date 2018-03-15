Overview
-----
The AbstractFileImporter is an abstract importer class and a subclass of [AbstractPlugin](AbstractPlugin).  
It declares two functions needed during the import, namely: preprocessingIfNeeded and processImport.  
Furthermore, it implements the [FileImporter](FileImporter) interface which specifies another function needed by all file importers: importData.  
The purpose of this class is to define functionality needed by all kinds of file importers.

---

Creating a new exporter plugin using the AbstractFileImporter
-----
If you want to create your own file based importer plugin, you can use the AbstractFileImporter as a starting point. Your importer will have to:

* implement the FileImporter interface
* provide an implementation for the function importData(String filePath)
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your importer plugin in its .properties file by adding more options.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. Take a look at the other abstract importer classes in order to determine which one fits your plugin best.
