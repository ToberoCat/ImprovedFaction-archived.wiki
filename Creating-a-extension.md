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
 

After you have done that, you need to create the project layout.
The packages need to be: extension.<YourExtensionNameinLowerCase>

Now create a Main.class. This will extend the io.github.toberocat.improvedfactions.extentions.Extension. Implement all functions.

After you have done that, it should look like this:
```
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

Now create a new registry. The first parameter is the name. The second is the current extension version. The thrid is a array of the factions version

Looks like this in my extension:

` 
   @Override
   protected ExtensionRegistry register() {
      return new ExtensionRegistry("Example", "Snap-1.0", new String[] {
         "BETAv4.0.0", "BETAv3.0.0"
   });
}
`