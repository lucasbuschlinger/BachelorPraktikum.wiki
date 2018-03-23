# Full list of dependencies

The following resources are necessary to use the OpenDiabetes base as well as for developing new ones. Plugins contain their specific needed libraries. If a plugins requires a plugin already used for the OpenDiabetes base it should not be included in the plugin (unnecessary redundancy).

***
## Plugin Framework for Java
The Plugin Framework for Java (PF4J) is the base of all plugins implemented.  
It provides all necessary functionality for implementing plugins.  
The source code and its community can be found here: [PF4J](https://github.com/decebals/pf4j).
OpenDiabetes is currently developed with [PF4J 2.0.0](https://github.com/decebals/pf4j/tree/release-2.0.0)

PF4J itself only has dependencies to the slf4j-api, which is thus also needed for OpenDiabetes and can be found here: [SLF4J](https://www.slf4j.org/)

## OrmLite
As all the data collected and worked with by OpenDiabetes is stored within a database, it is necessary to have functionality to do so. OrmLite provides this simple and lightweight functionality to interface with SQL and thus relational databases.
Currently the OrmLite-Core and OrmLite-JDBC libraries are used.
Its source code and documentation can be found here: [OrmLite](http://ormlite.com/)

## Log4j2
There is a lot of logging happening, especially when using the plugins.
Apache's Log4j2 is used to log all of this.
It's source code and documentation can be found here: [Log4j2](https://logging.apache.org/log4j/2.x/).  
The following Log4j2 libraries are used:
- []()
- []()

## GSON
As database dumps can both be imported and exported there is need for a typical data structure.
To do so Googles GSON library is used to de-/serialize entries.
Its source code and documentation can be found here: [GSON](https://github.com/google/gson)

## JavaCSV
As data can both be imported and exported from/to CSV based files a reader and writer to do so is required.
OpenDiabetes uses JavaCSV for this.
Its source code and documentation can be found here: [JavaCSV](https://sourceforge.net/projects/javacsv/)