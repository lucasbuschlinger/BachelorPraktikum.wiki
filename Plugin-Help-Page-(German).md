This is an example help page. It needs to be provided in a German localized version as a help-de.md file in every plugin. You can also find this template in the following languages here:

* [English](Plugin-Help-Page-(English))

**The German help files must be named `help-de.md` and placed in the plugin root folder (where also the `plugin.properties` is located).**

# Sample Plugin
Version: 1.0.1  
Klassifikation: Importer

Übersicht
-----
Das Sample Plugin ist ein Importer-Plugin, das Daten im .smpl-Format importiert.

Beispiel Datensatz
-----
Das .smpl-Format wird von Sample Corp verwendet. Ein Beispiel für das Format lässt sich unter http://example.com/sample.smpl finden.

Konfiguration
-----
Das Sample Plugin bietet folgende Konfigurationsmöglichkeiten:

| Schlüssel  | Wert | Beschreibung | notwendig
| ------------- | ------------- |  ------------- | ------------- |
| fromDate | DD.MM.YYYY | Das Datum, ab dem Daten aus der .smpl-Datei importiert werden sollen. | x
| toDate | DD.MM.YYYY | Das Datum, bis zu dem Daten aus der .smpl-Datei importiert werden sollen. | 

Benötigte Plugins 
-----
Das Sample Plugin benötigt das CSVImporterPlugin (http://example.com/CSVImporter).