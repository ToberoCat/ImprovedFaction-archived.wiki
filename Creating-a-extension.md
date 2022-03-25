# Knowlegde
First things first: You need to have at least **some experience** with writing code in **java** and with the **spigot api**

Without knowing at least the basics, you will get confused very fast & your code won't work as efficent as it is intended to do

# Setup

In this tutorial, I will tell you how to create your first extension and load hook it up with the improved factions system


Currently there is no maven / gradle bind. So you need to create a new project, add spigot as dependency and the imporvedFactions file (Downloadable [here](https://www.spigotmc.org/resources/improved-factions.95617/))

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