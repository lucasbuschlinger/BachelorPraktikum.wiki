# Decide where to start
Writing a new Importer is an easy task. To do so you must write a plugin extending the Importer Interface. There are two options to continue:
1. Implement either the **FileImporter** or **CrawlerImporter** interface from scratch
2. Use one of the existing abstractions **AbstractFileImporter** -->  **CSVImporter** ([project ready to use, containing abstract classes](https://github.com/Magnusgaertner/OpenDiabetesImporterPlugin))

## Explaining the abstractions
### No abstraction (implementing the [Importer Interface](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/Importer.java))
This is the most generic point to start. Currently Importers are split into the two direct descendant interfaces namely [FileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/fileimporter/FileImporter.java) and [CrawlerImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/crawlerimporter/CrawlerImporter.java)

### AbstractImporter
The [AbstractImporter]() provides some protected fields that are generally useful as you import data. Moreover, 
it introduces a notifier function which you can use to communicate the status of you plugin. 
What you have to implement:
```java
    public String getImportFilePath();
    public void setImportFilePath(String filePath);
    public boolean importData();
    public boolean loadConfiguration(Properties configuration);
```

### FileImporter
FileImporter is a direct descendant of AbstractImporter. As long as you are planning to import data from a file, this abstraction is a good starting point. It handles file communication for you and gives you an InputStream containing the data 
What you have to implement:
```java
    protected void preprocessingIfNeeded(String filePath);
    protected boolean processImport(InputStream fileInputStream, String filenameForLogging);
    public boolean loadConfiguration(Properties configuration);
```
### CSVImporter
If you are going to import CSV data this is your starting point. For ease of use, there is a [project]() with all but the actual importing methods implemented to build your plugin. Please see the tutorial on this project.
What you have to implement:
```java
    protected List<VaultEntry> parseEntry(CsvReader csvReader);
    protected void preprocessingIfNeeded(String filePath);
```

## The Importer Interface

TODO add the plugin interface

