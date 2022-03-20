# Creating file
```java
import org.bukkit.plugin.java.JavaPlugin;
import org.kayteam.api.simple.yaml.SimpleYaml;

public class pluginExample extends JavaPlugin {

    // In line
    private final SimpleYaml inLine = new SimpleYaml(this, "nameWithoutFileExtension");

    // In onEnable
    private SimpleYaml inOnEnable;

    @Override
    public void onEnable() {
        inOnEnable = new SimpleYaml(this, "nameWithoutFileExtension");
    }

}
```
# Register file
```java
simpleYaml.registerYamlFile();
```
# Reload file
```java
simpleYaml.reloadYamlFile();
```
# Save file
```java
simpleYaml.saveYamlFile();
```