# Decide where to start
Writing a new Importer is an easy Task. To do so you must write a Plugin extending the Importer Interface. There are two options to continue:
1. Implement the Importer Interface from Scratch
2. Use one of the existing abstractions **AbstractImporter** --> **FileImporter** --> **CSVImporter**

## Explaining the abstractions
### No abstraction (impolementing the Importer Interface)
This is the most generic point to start.
What you have to implement:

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

