Overview
-----
After importing data we usually want to apply data mining and machine learning in order to get new information. However, there is still one small step that needs to be done prior to that: Interpreting the data. During interpretation, related data is noticed and unnecessary data is thrown away. As there are multiple interpreters that share similar functionality, we created the abstract class VaultInterpreter which serves as base class for all actual interpreters.

---

### VaultInterpreter

The VaultInterpreter is an abstract subclass of [AbstractPlugin](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/common/AbstractPlugin.html). It provides access to the database, as almost all interpreters will need that to preprocess the data. Furthermore, it implements the [Interpreter](Interfaces#interpreter) interface which specifies a function needed by all interpreters: `interpret(List<VaultEntry> input)`. If you want to create your own interpreter plugin, you can use the VaultInterpreter as a starting point.  
Its JavaDoc can be found [here](https://lucasbuschlinger.github.io/BachelorPraktikum/de/opendiabetes/vault/plugin/interpreter/VaultInterpreter.html).

---

If you decided that you want to use the VaultInterpreter as base class, your plugin will need to

* provide an implementation for the function `interpret(List<VaultEntry> input)`
* provide an implementation for all other abstract functions / functions declared in the implemented interfaces
* have a .properties file.

The .properties file should at the very least contain the key compatiblePlugins, which is used to determine which other plugins are compatible with it. If needed, you can further configure your interpreter in its .properties file by adding more options.
