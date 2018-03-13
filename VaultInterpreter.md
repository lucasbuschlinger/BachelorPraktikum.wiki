Overview
-----
Version 0.0.1  
Classification: Interpreter

The VaultInterpreter is an abstract class which all actual interpreter plugins currently inherit from. It is also a subclass of [AbstractPlugin](AbstractPlugin). It defines basic functionality needed by most interpreters, such as access to the database. Furthermore, the VaultInterpreter implements the [Interpreter](Interpreter) interface which specifies another function needed by all interpreters: The interpret function.

---

Creating a new interpreter plugin using the VaultInterpreter
-----
In order to create your own interpreter plugin you need to adhere to the above-mentioned structure. Specifically, every interpreter plugin needs to:

* implement the Interpreter interface
* provide an implementation for the function interpret(List<VaultEntry>)
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your interpreter plugin in its .properties file by adding more options.