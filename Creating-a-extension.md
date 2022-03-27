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

## Loading your extension

When you have confirmed that your code looks similar to the mine, you can now click on your project > Export > jar file.
Then press next. Select your plugin folder and go to ImprovedFactions. In there you will find a folder called Extensions. If there ain't one, create it. In there place your Extension. It must have the same name as your package (Casing will be ignored).

Afer you have set it as path, press Finish and confirm, if you get any warnings.

Now reload your server. If everything went right, you should now see the message appear saying:
Successfully loaded <ExtensionName> version <Version>

If you get any errors, please check if your registry was writen correctly. If you still have problems, join my support discord. I will help you personally

# Functions

`preInit()` => This gets called to before many data gets loaded. Add here your DataListeners (eg: FactionDataLoader) Return true if the plugin can enable, false for disabling

`OnEnable()` => This gets called when the extension should enable

`OnDisable()` => This gets called when the extension should disable

# Adding commands

First you need to create a new package. It doesn't matter where you put this, but I will put it in `extension.example.commands`
In the newly created package add a new java file, I will call it `KillMemberCommand.java`. This class should extend SubCommand. Implement all functions and a contructor.

When you added everything, it will look like this:
```java
package extension.example.command;

import io.github.toberocat.improvedfactions.commands.subCommands.SubCommand;
import org.bukkit.entity.Player;

import java.util.List;

public class KillMemberCommand extends SubCommand {
    
    public KillMemberCommand(String subCommand, String descriptionKey) {
        super(subCommand, descriptionKey);
    }

    @Override
    protected void CommandExecute(Player player, String[] strings) {
        
    }

    @Override
    protected List<String> CommandTab(Player player, String[] strings) {
        return null;
    }
}
```
 
Now remove the constructor arguments and place them manually. When you have done that, you can start adding functionallity
CommandTab gets executed whenever a player has entered your command. To get all tab resolts after it, you need to return A List with Strings.

CommandExecute triggers everytime your command gets called

getSettings is a methode that allows you to set command execution requirements.


Final command:
```java
package extension.example.command;

import io.github.toberocat.improvedfactions.commands.subCommands.SubCommand;
import io.github.toberocat.improvedfactions.commands.subCommands.SubCommandSettings;
import io.github.toberocat.improvedfactions.factions.Faction;
import io.github.toberocat.improvedfactions.factions.FactionUtils;
import org.bukkit.Bukkit;
import org.bukkit.OfflinePlayer;
import org.bukkit.entity.Player;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class KillMemberCommand extends SubCommand {

    public KillMemberCommand() {
        super("killMember", ""); // Description keys will be covered with the lang files
    }

    @Override
    public SubCommandSettings getSettings() {
        return super.getSettings().setNeedsFaction(SubCommandSettings.NYI.Yes).setNeedsAdmin(true);
    }

    @Override
    protected void CommandExecute(Player player, String[] args) {
        if (args.length != 1) {
            CommandExecuteError(CommandExecuteError.NotEnoughArgs, player);
            return;
        }
        
        Faction faction = FactionUtils.getFaction(player); // faction wont be null, unless there is a problem within the code
        OfflinePlayer offlinePlayer = Bukkit.getOfflinePlayer(args[0]);
        if (offlinePlayer == null) {
            CommandExecuteError(CommandExecuteError.PlayerNotFound, player);
            return;
        }
        
        if (Arrays.stream(faction.getMembers()).noneMatch(x -> x.getUuid().equals(offlinePlayer.getUniqueId()))) {
            player.sendMessage("Player isn't in your faction");
            return;
        }
        
        player.sendMessage("Killed player " + args[0]);
        if (!offlinePlayer.isOnline()) return;
        
        offlinePlayer.getPlayer().damage(999999);
    }

    @Override
    protected List<String> CommandTab(Player player, String[] strings) {
        Faction faction = FactionUtils.getFaction(player);
        if (faction == null) return new ArrayList<>();
        
        return Arrays.stream(faction.getMembers()).map(x -> Bukkit.getOfflinePlayer(x.getUuid()).getName()).toList();
    }
}
```
