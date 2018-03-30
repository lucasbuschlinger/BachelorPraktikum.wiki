# Decide where to start
Writing a new Importer is an easy task. To do so you must write a plugin extending the Importer Interface. There are two options to continue:
1. Implement either the **FileImporter** or **CrawlerImporter** interface from scratch
2. Use one of the existing abstractions **AbstractFileImporter** -->  **CSVImporter** ([project ready to use, containing abstract classes](https://github.com/Magnusgaertner/OpenDiabetesImporterPlugin))
Either way it is recommended to start with this easy to start [project](https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial).

## Explaining the abstractions
### No abstraction (implementing the [Importer Interface](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/Importer.java))
This is the most generic point to start. Currently Importers are split into the two direct descendant interfaces namely [FileImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/fileimporter/FileImporter.java) and [CrawlerImporter](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/src/de/opendiabetes/vault/plugin/importer/crawlerimporter/CrawlerImporter.java) which should be implemented instead of the Importer interface itself.

### AbstractFileImporter (FileImporter)
The [AbstractFileImporter]() provides some protected fields that are generally useful as you import data. Moreover, 
it introduces a notifier function which you can use to communicate the status of you plugin. 
What you have to implement:
```java
    public List<VaultEntry> importData(final String filePath);
    protected boolean loadPluginSpecificConfiguration(Properties configuration)
```

```
### CSVImporter
If you are going to import CSV data this is your starting point. 
What you have to implement:
```java
    protected List<VaultEntry> parseEntry(CsvReader csvReader);
```


