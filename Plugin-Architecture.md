## Overview
There exist three types of plugins:
  - Importer plugins
  - Interpreter plugins
  - Exporter plugins

Each of these types represents a step in processing data on their way to the database or out of it.
***
### Importer
Importer plugins have the task to read any kind of file and transform their contents to so called [VaultEntries](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Internal-Data-Structures#vaultentry).  
There are currently importers to import from CSV and Json based data.
Especially for the CSV based importers there are several abstract classes which implement functionality used by multiple importers.

### Exporter
Exporter plugins have the task to either query data from the associated database or data they are given to. Currently there are exporters of the following kinds:
- To export data similar to VaultEntries to easily import them into other instances of OpenDiabetes
- To export data as a database dump
- To export only a slice of the data as CSV entries

The exporters also share several abstract classes from which they inherit functionality shared by multiple exporters.

### Interpreters
Interpreter plugins sit in between the importer plugins and the database. Their task is to find related entries and notice them. This is useful for later applied machine learning and data mining.