At some point you may want to create a new plugin type that is not a subclass of Importers/Exporters/Interpreters. The structure of OpenDiabetes, which uses [PF4J](https://github.com/decebals/pf4j) for its plugin management, allows you to easily accommodate this case by defining a so-called Extension Point.  

As defined by [PF4J](https://github.com/decebals/pf4j) the important parts for plugins are  
a) `ExtensionPoint`  
b) `Extension`  
An `ExtensionPoint`defines the hook of the plugin to hang onto. This is a 1-n relation, so there can be an endless amount of plugins defined to a single ExtensionPoint. Extension points usually are either a Java Interface or an abstract Java Class, which defines the base functionality shared and subsequently implemented by all plugins of that type.

When using an interface as an Extension Point, the code has to look something like this:  
```
public interface Magic extends ExtensionPoint {
    
   // You may declare any number of methods/functions in here,
       but bear in mind that these have to be implemented in ALL of this type.

   public void setVariable(Object variable);
   public Object getVariable();
}
```
Similarly, it looks like this when declaring an abstract class as an Extension Point:
```
public abstract class Magic extends ExtensionPoint {

   // Again, you may declare and define any number of methods/functions in here,
       but bear in mind that these have to be implemented in ALL of this type.

   private int magicNumber;

   public void setMagicNumber(int n) {
      this.magicNumber = n;
   }
   public int getMagicNumber() {
      return this.magicNumber;
   }

   public abstract int square();
   public abstract double root();
}
```

Now that the definition of `ExtensionPoint`s is out of the way, let's look at the actual implementation of plugins:  
At this step it does not matter, whether the ExtensionPoint was declared as an Interface or an abstract Class.  
We still are obliged to follow PF4Js definitions, which makes it necessary to wrap the implementation inside an extension of the `Plugin` class, which will then look like that:
```
public class MagicPlugin extends Plugin {
   
   // The constructor which is used by the framework to instantiate the plugin.
       It has to match the super's, for more info see PF4
   public MagicPlugin(final PluginWrapper wrapper) {
      super(wrapper);
   }

   // Now this is where the actual implementation of the plugin follows
        This class has to implement/inherit the Interface/abstract class defined as ExtensionPoint
        or inherit any class doing that.
   @Extension
   public static class MagicPluginImplementation extends Magic {
      public int square() {
         ...
      }
      public double root() {
         ...
      }
   }
}
```
Be aware that only methods declared in the Interface/abstract Class will be accessible when loading the plugin as the specific implementation details cannot be known in advance.

In order for our [ant build script](Building-(Ant-Targets)) to find the plugin there has to be a `plugin.properties` in every package implementing an actual plugin. This file is used by the PF4J `PluginManager` and with it by the `PluginClassLoader` to find the class containing the implemented plugin.  
Thus any package containing an implementation of a plugin has to look like this:
```
package
-- package holding the implementation
---- help.md
---- PluginImplementation.java
---- <pluginid>.properties
---- plugin.properties

```

Note that this structure is introduced solely by our build script and is independent of the plugin structure needed by the underlying PF4J implementation. 

The most important contents of the plugins.properties file are the plugin's name(ID), location of the class, its dependencies to other plugins, developer of the plugin and its version. It will then look like this (at the example of the above MagicPlugin):
```
plugin.class=de.opendiabetes.plugin.MagicPlugin
plugin.dependencies=
plugin.id=MagicPlugin
plugin.provider=OpenDiabetes
plugin.version=1.0.0
```