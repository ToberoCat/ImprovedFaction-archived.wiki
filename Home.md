Welcome to the ImprovedFaction wiki!
Here I will explain how to use this plugin on your server

### For devs:
I will explain how to create a extension with examples of the already existing ones.

# Setup

You need to have some experience with java / spigot.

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


