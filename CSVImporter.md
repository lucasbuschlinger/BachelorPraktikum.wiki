Overview
-----
The CSVImporter is an abstract subclass of [AbstractFileImporter](AbstractFileImporter).  
It provides an implementation for the function processImport, which it inherits from the AbstractFileImporter.  
The purpose of this class is to define functionality needed by importers that are based on CSV files.

---

Creating a new exporter plugin using the CSVImporter
-----
If you want to create your own importer plugin to import CSV based files, you can use the CSVImporter as a starting point. Your importer will have to:


* implement the FileImporter interface
* provide an implementation for the function importData(String filePath)
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your importer plugin in its .properties file by adding more options.

You are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. Take a look at the o
ther abstract importer classes in order to determine which one fits your plugin best:
