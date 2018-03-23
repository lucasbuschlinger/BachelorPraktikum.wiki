# Overview
This article covers the build script used for both the plugin and base assembly as well as using additional features and tools, the [build.xml](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/build.xml).  
It uses [Apache Ant](https://ant.apache.org/), which is supported by most IDEs.  
If you prefer a different build tool, take a look at [PF4J's documentation](http://www.pf4j.org/) for how to build plugins properly.

# Targets
## build-base
This target builds the base of OpenDiabetes as a JAR file. After building, this JAR can be used as a library in projects using OpenDiabetes, such as a GUI.  
Simply run `ant build-base` or execute the target from within an IDE. The compiled JAR will then reside inside the `export` folder.

## plugin
This target builds all plugins, who's source code is located in the [`plugins`](https://github.com/lucasbuschlinger/BachelorPraktikum/tree/master/plugins/de/opendiabetes/vault/plugin) folder. For information on how to write plugin see the [Creating Plugins](Creating-Plugins) article. Plugins will be build as ZIP archives containing all compiled source files, the properties files and the plugin's libraries.  
Simply run `ant plugin` or execute the target from within an IDE. The build plugins will then reside inside the `export` folder.

## clean
This target cleans the working directory by cleaning all folders containing production results, namely the `out`, `plugins_out` and `export` folders. This may come in handy, if the source code has been changed and compilation fails (for example _missing classes_ errors).  
Simply run `ant clean` or execute the target from within an IDE and no build artifacts will remain in your working directory.

## reports
This target generates HTML reports for both static code analysis as well as JUnit tests. For static code analysis the tools [FindBugs](http://findbugs.sourceforge.net/) and [checkstyle](http://checkstyle.sourceforge.net/) are used, the latter of which uses a customized rule set of the [sun_checks](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/sun_checks.xml), which can be viewed [here](https://github.com/lucasbuschlinger/BachelorPraktikum/blob/master/reports/resources/checkstyle/sun_checks.xml).  
Simply run `ant reports` or execute the target from within an IDE. The generated reports will then reside inside `reports` folder. You may also run each part individually by calling either `ant checkstyle`, `ant findbugs` or `ant test`.

## doc
This target generates the [JavaDoc](http://www.oracle.com/technetwork/java/javase/tech/index-137868.html) documentation. It is used in combination with continuous integration to update the documentation automatically. OpenDiabetes' JavaDoc can be seen [here](https://lucasbuschlinger.github.io/BachelorPraktikum/).
Simply run `ant reports` or execute the target from within an IDE. The full JavaDoc will then reside inside the `docs` folder.

---
### Notes
- It is of course also still possible to use the tools and plugins of your favorite IDE to run the static analyses, test or build the documentation.
- It might be beneficial to add the build.xml as a build script to your IDE as it should make using it easier and more convenient. Check your IDE's manual on how to do so.