# Creating files

```java
import org.bukkit.plugin.java.JavaPlugin;
import org.kayteam.api.yaml.Yaml;

public class pluginExample extends JavaPlugin {

    // Create Yaml
    private final Yaml file;

    @Override
    public void onEnable() {
        file = new Yaml(this, "nameWithoutExtension");
    }

}
```

# Register the file
```java
// Register FileConfiguration
file.registerFileConfiguration();
```

# Reload the file
```java
// Reload FileConfiguration
file.reloadFileConfiguration();
```

# Get Bukkit FileConfiguration
```java
// Get FileConfiguration
file.getFileConfiguration();
```

# Save FileConfiguration
```java
// Save FileConfiguration
file.saveFileConfiguration();
```

# Setting values
```java
// Set values
file.set("string", "text");
file.set("integer", 1);
file.set("double", 1.0);
file.set("boolean", true);

// MATERIAL, AMOUNT, NAME, LORE, FLAGS, ENCHANTMENTS, DATA, DURABILITY, NBT, HEAD-OWNER
// Material ID can be in any version, exampl: GRASS_BLOCK is the same to 2
file.set("itemStack", itemStack);

// WORLD, X, Y, Z, YAW, PITCH
file.set("location", location);
```

# Getting values
```java
// Get String
file.getString("path");
// Get String or default value
file.getString("path", "defaultValue"); // Default value if path is null
```

# Checking value exist
```java
file.contains("path"); // Return boolean
```

# Checking value type
```java
file.isString("path") // Return boolean
```

# Send messages to CommandSender from file
```java
// Normal message sender with color translation (&)
file.sendMessage(player, "message.path"); // Path can be normal String or List
file.sendMessage(player, "message.path", new String[][]{{"%playerName%", player.getName()}, {"%xpLevel%", String.valueOf(player.getLevel())}}); // String placeholder replacement
```

# Replacing ItemStack with placeholders
```java
ItemStack itemReplaced = Yaml.replace(itemStack, new String[][]{{"%id%", "S39SAD9213"}, {"%level%", String.valueOf(19)}});
ItemStack itemReplacedWithPlayerContext = Yaml.replace(itemStack, player, new String[][]{{"%id%", "S39SAD9213"}, {"%level%", String.valueOf(19)}});
```