# Overview
The following data structures are available for internal use within OpenDiabetes:
* [VaultEntry](#vaultentry)
* [SliceEntry](#sliceentry)

The VaultEntry data structures is the one to use when importing data from arbitrary files, no matter their form, as it is the primary interface to the database. SliceEntry should only be used internally when using an actual slice of data. 

For more available data structures see: [Data Structures](Data-Structures)

---
### VaultEntry
The VaultEntry data structure is the format into which all external data will be converted to while importing. It also represents the relational model with which the data is stored in the database. Take a look at the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntry.html) to see which fields the VaultEntry currently supports.   
Other information specific to OpenDiabetes and the VaultEntry are its Type, the [VaultEntryType](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryType.html), as well as the [VaultEntryAnnotation](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryAnnotation.html) and their [VaultEntryAnnotation.TYPEs](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryAnnotation.TYPE.html): The VaultEntryType denotes the type of the VaultEntry, so for example whether the entry holds information related to exercising or blood glucose levels. The VaultEntryAnnotation adds further information, such as the vendor of the CGM device used or the whether the exercise was running, cycling or something else.

---
### SliceEntry
The SliceEntry data structure is intended to be used internally in combination with filters. It represents a slice taken out of the overall data, as such it specifies the point in time it starts and how big (or rather how long) the slice is. For more specific information on which fields and methods it offers, you should take a look at the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/SliceEntry.html) as it contains the most up-to-date information on the SliceEntry data structure.   
Similarly to the VaultEntry, there is additional information encapsulated in SliceEntries, such as the [SliceFilterType](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/SliceFilterType.html).   

Also available is the [SliceType](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/SliceType.html), denoting the size of a slice. This is currently **unused** and may be deprecated in the future.