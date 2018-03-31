Overview
-----
The OpenDiabetes project contains many different classes used for many different things, whether it's importing data in various formats, interpreting data in certain ways or exporting different parts of the processed data.  
However, they all have some things in common, which is why we created interfaces that define some of the things certain subsets of all plugins need to do.  
In the following sections you can find more information on these interfaces.

---

## General interfaces implemented by all plugins

### OpenDiabetesPlugin

The OpenDiabetesPlugin is the most general interface there is. It defines some things that every plugin, no matter if importer, interpreter or exporter, needs.  
First of all, one thing every plugin needs is a way to log its messages so you can read the potential warnings that might occur. This is what `LOG` is for.  
Secondly, there's the function `loadConfiguration(Properties configuration)`, which is used to load the configuration options of plugins from their .properties files.  
Then there's the function `getListOfCompatiblePluginIDs()`, which is used to get all plugins that are compatible with the calling one.  
Finally, the OpenDiabetesPlugin defines the interface StatusListener and the function called `registerStatusCallback(StatusListener listener)`. The point of StatusListeners is to allow the GUI to notice when a plugin's status updates. This is used in the [AbstractPlugin](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/common/AbstractPlugin.html)'s function `notifyStatus`, which in turn is used multiple times during every import and export process as well as during interpretation.  
You can find the OpenDiabetesPlugin's JavaDoc [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/common/OpenDiabetesPlugin.html).

---

## Interfaces implemented by subsets of all plugins

Unlike the OpenDiabetesPlugin, the following interfaces are not used by every single plugin, as they define more specific functionality that only some types of plugins need.

### Importer

The Importer is a general importer interface. It extends OpenDiabetesPlugin and ExtensionPoint, which is required by PF4J in order for plugins to work. Currently, no actual importer directly implements this interface, as the importers are split up in two types: File-based importers and crawler importers. There is a subinterface for each of these types as well.  
The Importer's JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/Importer.html).

### FileImporter

The FileImporter is a subinterface of Importer and declares the function `importData(String filePath)`, which every file importer needs during its import process.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/fileimporter/FileImporter.html).

### CrawlerImporter

The CrawlerImporter is a subinterface of Importer and declares the function `importData(String username, String password)`, which every crawler importer needs during its import process.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/importer/crawlerimporter/CrawlerImporter.html).

---

### Interpreter

The Interpreter is a general interpreter interface. It extends OpenDiabetesPlugin and ExtensionPoint, which is required by PF4J in order for plugins to work. Currently, every interpreter implements this interface and needs to provide an implementation for `init(VaultDAO database)` and `interpret(List<VaultEntry> input)`.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/interpreter/Interpreter.html).

---

### Exporter

The Exporter is a general exporter interface. It extends OpenDiabetesPlugin and ExtensionPoint, which is required by PF4J in order for plugins to work. Currently, every exporter implements this interface and needs to provide an implementation for `exportDataToFile(String filepath, List<U> data)`.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/exporter/Exporter.html).
