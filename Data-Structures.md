# Overview
This following data structures are available for use within OpenDiabetes:   
* Internal:
  * [VaultEntry](#VaultEntry)
  * [SliceEntry](#SliceEntry)
* For exporting:
  * [CSVEntry](#CSVEntry)
  * [SliceCSVEntry](#SliceCSVEntry)
  * [VaultCSVEntry](#VaultCSVEntry)

---
### VaultEntry
The VaultEntry data structure is the format into which all external data will be converted to while importing. It also represents the relational model with which the data is stored in the database. Take a look at the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntry.html) to see which fields the VaultEntry currently supports.   
Other information specific to OpenDiabetes and the VaultEntry are its Type, the [VaultEntryType](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryType.html), as well as the [VaultEntryAnnotation](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryAnnotation.html) and their [VaultEntryAnnotation.TYPEs](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/VaultEntryAnnotation.TYPE.html): The VaultEntryType denotes the type of the VaultEntry, so for example whether the entry holds information related to exercising or blood glucose levels. The VaultEntryAnnotation adds further information, such as the vendor of the CGM device used or the whether the exercise was running, cycling or something else.

---
### SliceEntry

---
## Data Structures for exporting data
These data structures are used to prepare the data fetched from the data for the export.
They thus represent how the data looks in the exported files.

### CSVEntry

---
### SliceCSVEntry

---
### VaultCSVEntry