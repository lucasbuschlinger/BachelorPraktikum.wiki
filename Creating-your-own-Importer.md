Before you can begin writing a new Importer plugin it is good to clarify in advance what the basic operations are which the Importer plugin does and which provided functionality it can implement and use from the existing OpenDiabetes Importer system.

1. Plugin imports CSV type of files: See [CSVImporter](Importers#csvimporter)

2. Plugin imports contents from one or multiple files: See [AbstractFileImporter](Importers#abstractfileimporter)

3. Plugin imports from crawled websites: See [CrawlerImporter](Importers#crawler-importers)

4. None of the above: Checkout the [Importer Interface](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/Importer.html) in the JavaDoc documentation

It is recommended to start with the [Boilerplate project](https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial).