# Interfaces

## Overview
Interfaces define the existing types of plugin and are on top of the plugin hierarchy. They can be found in the base package. An interface conduces the most general form of each plugin and thus, declares all methods that are shared by all plugins of this type. Interfaces extend ExtensionPoint as defined in PF4J (@link).
One chooses an interface as a starting point, thereby interfaces may extend lower level interfaces, hence a better specification is possible. According to which type of data, it can be easier to choose one of the provided interfaces which already extends lower, more general?! specific interfaces.
Once one has checked the general and more specific interfaces, the next step are the abstract classes inheriting from the interfaces. Furthermore, it must be considered one thing. Every plugin descents from the AbstractPlugin which extends the interface OpenDiabetesPlugin. So, the Importer, Exporter and Interpreter Interface have to extends OpenDiabetesPlugin as well.

## Currently provided interfaces:
[Importer](insertlinktoVEhere)   
[Exporter](insertlinktoVEhere)   
[Interpreter](insertlinktoVEhere)   

## How to use interfaces to create a new plugin:
Creating a new plugin, one has to choose the category (Importer, Interpreter and Exporter). According to which basic type the plugin refers to, there are already interfaces which provide functionality for the specific types. Proceeding from this, abstract classes have to be examined as the next step.

## Creating an interface :
One may create an interface if a new type required and does not exists yet. It extends from one of the three basic existing types, Importer, Interpreter, Exporter.?!



