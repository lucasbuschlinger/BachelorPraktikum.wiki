Before you can begin writing a new interpreter plugin, it is a good idea to clarify in advance which basic operations the interpeter plugin needs to and which provided functionality it can implement and use from the existing OpenDiabetes interpeter system.

1. Plugin needs access to the database: See [VaultInterpeter](Interpreters#vaultinterpreter)

2. Plugin does not need access to the database: See the [Interpreter](Interfaces#interpreter) interface
 
It is recommended to start with the [Boilerplate project](https://github.com/Magnusgaertner/OpenDiabetesPluginTutorial).

