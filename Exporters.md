Overview
-----
Obviously, after processing data and gaining new information we also want to be able to export data. There are different exporting formats available, however they all have some things in common. For example, every exporter takes data and writes it to a file. In order to keep the project structured and to avoid redundancy we have created multiple abstract exporter classes that support different ways of exporting.  
In the following you can find more information on these classes as well as some tips for creating your own exporters using the existing hierarchy.

---

### FileExporter

The FileExporter is the most abstract exporter class of the OpenDiabetes project. At the moment, all other abstract exporter classes as well as most of the actual exporter plugins inherit from this class. It is also a subclass of [AbstractPlugin](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/common/AbstractPlugin.html).  
The FileExporter introduces two functions: `writeToFile(final String filepath, final List<T> data)` and `prepareData(List<U> data)`. It provides an implementation for `writeToFile(final String filepath, final List<T> data)` that is useful for exporting files in general. Furthermore, it implements the [Exporter](Interfaces#exporter) interface which specifies another function needed by all exporters: `exportDataToFile(String filepath, List<U> data)`.  
The purpose of this class is to define functionality used by all file exporters.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/exporter/FileExporter.html).

### CSVFileExporter

The CSVFileExporter is a direct, abstract subclass of the FileExporter. It provides a more specific implementation of the function `writeToFile(final String filepath, final List<T> csvEntries)` which is fit for exporting [CSVEntries](Data-Structures-for-Exporting#csventry).  
The purpose of this class is to define functionality used by all CSV-based file exporters.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/exporter/CSVFileExporter.html).

### VaultExporter

The VaultExporter is an abstract subclass of the FileExporter and a direct subclass of the CSVFileExporter. It provides an implementation of the function `prepareData(final List<VaultEntry> data)` which converts [VaultEntries](Internal-Data-Structures#vaultentry) to [VaultCSVEntries](Data-Structures-for-Exporting#vaultcsventry).  
The purpose of this class is to define functionality used by exporter plugins that export VaultCSVEntries as .csv files.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/exporter/VaultExporter.html).

---

If you want to create a new exporter as subclass of one of the above-mentioned abstract classes, your exporter will need to

* provide an implementation for the function `exportDataToFile(String filepath, List<U> data)`
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your exporter in its .properties file by adding more options.
