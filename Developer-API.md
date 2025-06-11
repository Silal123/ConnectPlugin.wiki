# ConnectPlugin Developer API
The plugin of course has a developer api too. Here you can find a short tutorial on how to use it.

## Add the dependency
For the api to work you need to add the plugin .jar as a dependency to your project.

Maven Example:
```xml
<dependency>
    <groupId>dev.silal.connectplugin</groupId>
    <artifactId>connectplugin</artifactId>
    <version>VERSION</version>
    <scope>system</scope>
    <systemPath>path/to/your/plugin.jar</systemPath>
</dependency>
```

## Get the instance
```java
ConnectPlugin.getInstance()
```

## Set player data example:
```java
ConnectPlugin.getInstance().getDataStorage().getPlayer(UUID/PLAYER).setValue(KEY, VALUE)
```

## Events
Register a listener:
```java
Bukkit.getPluginManager().registerEvents(new LISTENER, this);
```

DiscordUserChatEvent:
```java
public class DiscordPlayerChatListener implements Listener {

    @EventHandler
    public void onDiscordPlayerChat(DiscordPlayerChatEvent event) {
        System.out.println(event.getMessage());
        System.out.println(event.getDiscordUserName());

        event.setFormat(event.getDiscordUserName() + ", " + event.getDiscordUserId() + ": %s");
    }
}
```