Before you can begin writing a new importer plugin, it is a good idea to clarify in advance which basic operations the importer plugin needs to do and which provided functionality it can implement and use from the existing OpenDiabetes Importer system.

1. Plugin imports CSV type of files: See [CSVImporter](Importers#csvimporter)

2. Plugin imports contents from one or multiple files: See [AbstractFileImporter](Importers#abstractfileimporter)

3. Plugin imports from crawled websites: See [CrawlerImporter](Importers#crawler-importers)

4. None of the above: Check out the [Importer](Interfaces#importer) interface 

It is recommended to start with the [Boilerplate project](https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial).