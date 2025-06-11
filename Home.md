# ConnectPlugin wiki
On this page you can find all informations about this plugin

## Setup
**1. Create a 'Server'**
- use /setup
- choose the Server option
- use Create New to create a new Server
- now you could configure a **live chat channel** or a server info channel
- if you are ready hit save
- close this menu
- reopen the server menu using /setup > Servers > Your Server
- Now copy the token in the embed

**2. Install the Plugin** <br>
Install the plugin from https://plugin.conbot.xyz

**3. Insert the Token** <br>
Insert the token into the plugin configuration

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

### `/cp scoreboard bind <objective> <key>`
> This command is used to bind a objective to a data key
> The **key** needs to be configured in teh setup menu of the discord bot
> **Permission:** connect.server.setup

### `/cp scoreboard remove <objective>`
> Remove a bound scoreboard objective
> **Permission:** connect.server.setup

### `/cp scoreboard list`
> List all bound scoreboards
> **Permission:** connect.server.setup

## Configuration
The configuration file is found at `/plugins/ConnectPlugin/config.yaml`:
```yaml
apiKey: YOUR_API_KEY <- please insert your api key
```