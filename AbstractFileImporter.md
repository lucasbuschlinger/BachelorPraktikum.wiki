Overview
-----
The AbstractFileImporter is an abstract importer class and a subclass of [AbstractPlugin](AbstractPlugin).  
It declares two functions needed during the import, namely: 
```java
 protected abstract List<VaultEntry> processImport(InputStream fileInputStream, String filenameForLogging);
```

Furthermore, it implements the [FileImporter](FileImporter) interface which specifies another function needed by all file importers: 
```java
 List<VaultEntry> importData(String filePath);
``` 
The purpose of this class is to define functionality needed by all kinds of file importers.
