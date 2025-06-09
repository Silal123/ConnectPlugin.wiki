# ConnectPlugin wiki
On this page you can find all informations about this plugin

## Commands
### `/link`
> This command is use to link yourself.

### `/unlink`
> This command is used to unlink yourself.

### `/bot`
> Get the invite of the discord bot.

### `/data <name/uuid> set <key> <value>`
> This command is used to set the data of a player. <br>
> The **key** needs to be configured in the setup menu of the discord bot
> **Permission:** connect.data.set

### `/data <name/uuid> get <key>`
> This command is used to get the data of a player <br>
> The **key** needs to be configured in the setup menu of the discord bot
> **Permission:** connect.data.get

## Configuration
The configuration file is found at `/plugins/ConnectPlugin/config.yaml`:
```yaml
apiKey: YOUR_API_KEY <- please insert your api key
```