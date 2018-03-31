Before you begin writing a new exporter plugin, it is a good idea to clarify in advance which basic operations the exporter plugin needs to do and which provided functionality it can implement and use from the existing OpenDiabetes exporter system.



1. Plugin exports CSV type of file: See [CSVFileExporter](Exporters#csvfileexporter)

2. Plugin exports contents to one or multiple files: See [FileExporter](Exporters#fileexporter)

3. Plugin exports VaultCSVEntries: See [VaultExporter](Exporters#vaultexporter)

4. None of the above: Check out the [Exporter](Interfaces#exporter) interface

It is recommended to start with the [Boilerplate project](https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial).

