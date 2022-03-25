# Knowlegde
First things first: You need to have at least **some experience** with writing code in **java** and with the **spigot api**

Without knowing at least the basics, you will get confused very fast & your code won't work as efficent as it is intended to do

# Setup

In this tutorial, I will tell you how to create your first extension and load hook it up with the improved factions system

## Downloading the plugin

Currently there is no maven / gradle bind. So you need download the file from spigotmc (Downloadable [here](https://www.spigotmc.org/resources/improved-factions.95617/)).

## Creating & setup for your extension

When you have done that, create a new none maven project (I'll be using [eclipse](https://www.eclipse.org/ide/) for this).
Now you need add the files as dependencies.

Click on your project > Properites > Java Build Path > Libraries > Add external JARS
Now select the improved factions jar and spigot jar

## Creating your extension

After you have successfully done that, you need to create the project layout.
The packages need to be: extension.<YourExtensionNameinLowerCase>

Now create a Main.class. This must extend `io.github.toberocat.improvedfactions.extentions.Extension`. Without the class, IF wont be able to load your extension.
Now you need to implement all functions.

Your code should look very similar to this:
```java
package extension.example;

import io.github.toberocat.improvedfactions.extentions.Extension;
import io.github.toberocat.improvedfactions.extentions.ExtensionRegistry;

public class Main extends Extension {
    
    @Override
    protected ExtensionRegistry register() {
        return null;
    }
}
```

### Creating your registry
This is very important for IF to recognize your extension. The most important thing is that your extension name is equal to your package
After the name, you have to pass the version and the versions the extension is compatible with (IF plugin version)

Now my Main.class looks like this:

```java
package extension.example;

import io.github.toberocat.improvedfactions.extentions.Extension;
import io.github.toberocat.improvedfactions.extentions.ExtensionRegistry;

public class Main extends Extension {
    
   @Override
   protected ExtensionRegistry register() {
      return new ExtensionRegistry("Example", "Snap-1.0", new String[] {
         "BETAv4.0.0", "BETAv3.0.0"
      });
   }
}

```

# Functions

`preInit()` => This gets called to before many data gets loaded. Add here your DataListeners (eg: FactionDataLoader) Return true if the plugin can enable, false for disabling

`OnEnable()` => This gets called when the extension should enable

`OnDisable()` => This gets called when the extension should disable

# Adding commands

First you need to create a new package. It doesn't matter where you put this, but I will put it in `extension.example.commands`
In the newly created package add a new java file, I will call it `Die.java`. This class should extend SubCommand. Implement all functions and a contructor.

When you added everything, it will look like this:
```java

```
 

