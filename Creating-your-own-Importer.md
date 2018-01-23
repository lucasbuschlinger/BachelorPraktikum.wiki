# Decide where to start
Writing a new Importer is an easy Task. To do so you must write a Plugin extending the Importer Interface. There are two options to continue:
1. Implement the Importer Interface from Scratch ([project ready to use, interface only](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Creating-Plugins))
2. Use one of the existing abstractions **AbstractImporter** --> **FileImporter** --> **CSVImporter** ([project ready to use, containing abstract classes](https://github.com/lucasbuschlinger/BachelorPraktikum/wiki/Creating-Plugins))

## Explaining the abstractions
### No abstraction (impolementing the Importer Interface)
This is the most generic point to start.
What you have to implement is the Importer Interface
http://github.com/lucasbuschlinger/BachelorPraktikum/blob/63f71d6f8f408d9a1d94c456f641be168689eaa8/src/de/opendiabetes/vault/plugin/importer/Importer.java#1
~~`test`~~
* TODO

### AbstractImporter
The AbstractImporter provides some protected fields that are generally usefull as you import data. Moreover, 
it introduces a notifier function which you can use to communicate the status of you plugin. 
What you have to implement:
* TODO

### FileImporter
FileImporter is a direct descendant of AbstractImporter. As long as you are planning to import data from a file, this abstraction is a good starting point. It handles file communication for you and gives you an InputStream containing the data 
What you have to implement:
* TODO

### CSVImporter
If you are going to import CSV data this is your starting point. For ease of use, there is a project with all but the actual importing methods implemented to build your plugin. Please see the tutorial on this project.

## The Importer Interface

TODO add the plugin interface

