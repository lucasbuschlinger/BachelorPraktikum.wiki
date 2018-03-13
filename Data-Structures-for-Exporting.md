# Overview
The following data structures are available in OpenDiabetes for exporting data to external files:
* CSV based Structures
  * [CSVEntry](#CSVEntry)
  * [SliceCSVEntry](#SliceCSVEntry)
  * [VaultCSVEntry](#VaultCSVEntry)
* JSON based Structures
  * [ODVDBJSONPseudoEntry](#ODVDBJSONPseudoEntry)

These data structures define how the exported data will look like inside export files. As such they all implement the [ExportEntry Interface](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/csv/ExportEntry.html) and thus define conversions from the internal data structures to textual forms, such as CSV or JSON.

For more available data structures see: [Data Structures](Data-Structures).

---
## CSV based Structures
These data structures all share being some sort of entries intended as comma-separated values.
### CSVEntry
The CSVEntry is the abstract class shared by all data structures representing CSV-based entries. As such it defines common values and methods shared among the specific data structures. To see which check the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/csv/CsvEntry.html).
### SliceCSVEntry
This data structure defines the conversion from [SliceEntry](Internal-Data-Structures#SliceEntry) to CSV. For specifics be sure to check the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/csv/SliceCsVEntry.html).
### VaultCSVEntry
This data structure defines the conversion from [VaultEntry](Internal-Data-Structures#VaultEntry) to CSV. For specifics check the [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/csv/VaultCsvEntry.html).

---
## JSON based Structures
### ODVDBJSONPseudoEntry
This data structure defines the conversion from [VaultEntry](Internal-Data-Structures#VaultEntry) to JSON used in the ODVDBJSONExporter and ODVDBJSONImporter. It uses Google's [GSON](https://github.com/google/gson) to do so. For specifics on available methods check it's [JavaDoc](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/container/csv/OdvDbJsonPseudoEntry.html).