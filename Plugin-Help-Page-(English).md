This is an example help page. It needs to be provided in an English localized version as a help.md file in every plugin. You can also find this template in the following languages here:

* [German](Plugin-Help-Page-(German))

**The English help file must be named `help.md` and placed in the plugin root folder (where also the `plugin.properties` is located).**

# Sample Plugin
Version: 1.0.1  
Classification: Importer

Overview
-----
The Sample plugin is an importer plugin, which imports data in the sample.smpl format.

Data example
-----
The .smpl format is a format used by the Sample Corp. An example can be found here: http://example.com/sample.smpl

Configuration
-----
The Sample plugin offers the following configuration options:

| key  | value | description | required |
| ------------- | ------------- |  ------------- | ------------- |
| fromDate | DD.MM.YYYY | The date from when the data in the provided smple file should be imported | x
| toDate | DD.MM.YYYY | The date until when the data in the provided smpl file should be imported | 

Required Plugins
-----
The Sample Plugin requires the CSVImporterPlugin (http://example.com/CSVImporter).