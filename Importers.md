Overview
-----
The first step of the OpenDiabetes pipeline is always the data import. In order to support different types of imports we implemented abstract classes fit for various data formats and ways of importing.  
In the following, you can get more information on each of the abstract importer classes as well as some tips for creating your own importers using the existing hierarchy.

---

## File-based importers

### AbstractFileImporter

The AbstractFileImporter is an abstract importer class and a subclass of [AbstractPlugin](AbstractPlugin).  
It declares two functions needed during the import, namely: `preprocessingIfNeeded(final String filepath)` and `processImport(InputStream fileInputStream, String filenameForLogging)`, though the former is deprecated and should not be used anymore.  
The AbstractFileImporter also implements the [FileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Interfaces#fileimporter) interface which specifies another function needed by all file importers: `importData(String filepath)`. As the import process is the same at its core for all file importers, the AbstractFileImporter also provides an implementation for `importData(String filepath)`.  
The purpose of this class is to define functionality needed by all kinds of file importers. Thus, if you want to create your own file-based importer plugin, you can use the AbstractFileImporter as a starting point.  
The JavaDoc of the AbstractFileImporter can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/fileimporter/AbstractFileImporter.html).

### CSVImporter

The CSVImporter is a direct, abstract subclass of the AbstractFileImporter.  
It declares more functions needed by CSV-based file importers, such as `setDelimiter(final char csvDelimiter)` and `parseEntry(CsvReader csvReader)`.  
Furthermore, it provides an implementation for the function `processImport(final InputStream fileInputStream, final String filenameForLogging)`, which basically just sets the delimiter to be used and parses the entries of the file.  
The purpose of this class is to define functionality needed by importers that are based on CSV files. If you want to create a plugin that imports data from a CSV file, extending the CSVImporter is a good idea.  
The JavaDoc of the CSVImporter can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/fileimporter/CSVImporter.html).

-----

Either way, all file-based importers need to

* implement the [FileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Interfaces#fileimporter) interface
* provide an implementation for the function `importData(String filePath)`
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your importer in its .properties file by adding more options.

---

## Crawler importers

What distinguishes crawler importers from file-based importers is that crawler importers get the data from the internet and need to authenticate themselves, while file based-importers simply parse local files in order to get data.  
There is currently no need for an abstract crawler importer class, however there is an interface named [CrawlerImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Interfaces#crawlerimporter). It declares a function that is needed by all crawler importers: `importData(String username, String password).`  
You can find the CrawlerImporter interface's JavaDoc [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/crawlerimporter/CrawlerImporter.html).

-----

If you want to create your own crawler importer, it will need to

* be a subclass of [AbstractPlugin](AbstractPlugin)
* implement the [CrawlerImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Interfaces#crawlerimporter) interface
* provide an implementation for the function `importData(String username, String password)`
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your importer in its .properties file by adding more options.

---

Again, you are encouraged to take advantage of the existing hierarchy in order to save yourself work and to keep the project structured. If, however, none of the above-mentioned classes fit your needs, feel free to implement your importer from scratch. You can find additional information on creating new plugins [here](Creating-plugins-of-other-types).
