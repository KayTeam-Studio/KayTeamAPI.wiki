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

// MATERIAL, AMOUNT, NAME, LORE, FLAGS, ENCHANTMENTS, DATA, DURABILITY, NBT, HEAD-OWNER, BASE64-TEXTURE
// Material ID can be in any version, example: GRASS_BLOCK is the same to 2
file.set("itemStack", itemStack);

// WORLD, X, Y, Z, YAW, PITCH
file.set("location", location);
```

# Getting values
```java
String string = file.getString("path");
String stringReplaced = file.getString("path", new String[][]{{"%playerName%", player.getName(), {"%xpLevel%", "20"}}}); // Get String with replacements
String stringWithDefaultValue = file.getString("path", "defaultValue"); // Get String of default value if path is null
boolean boolean = file.getBoolean("path");
int int =file.getInt("path");
long long = file.getLong("path");
double double = file.getDouble("path");
List<?> list = file.getList("path");
Location location = file.getLocation("path");
ItemStack itemStack = file.getItemStack("path");
```

# Checking value exist
```java
boolean containsPath = file.contains("path"); // Return boolean
```

# Checking value type
```java
// Return boolean
boolean isString = file.isString("path");
boolean isLocation = file.isLocation("path");
boolean isList = file.isList("path");
boolean isDouble = file.isDouble("path");
boolean isString = file.isString("path");
boolean isLong = file.isLong("path");
boolean isInt = file.isInt("path");
boolean isBoolean = file.isBoolean("path");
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