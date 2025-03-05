# `servers.json`
- `servers_folder` - the main server folder in which other servers are created
- `backups_folder` - the main backup folder in which backup folders for specific servers are created
- `servers_list` - list of servers and their info
	- `<server_name>` - name of the server
		- `server_type` - type of server (spigot, forge, neoforge, fabric)
		- `server_folder` - path to server
		- `backup_folder` - path to backups folder in which backups for the server are created
		- `game_version` - version of Minecraft the server is running
		- `notify_bot_settings` (optional) - settings for Telegram notifications
			- `[bot_token, chat_id, notify_mode (optional)}`

## Telegram Notify Mode
```
class NotifyMode(IntFlag):  
    SERVER_EVENTS = 1  
    PLAYER_CONN_EVENTS = 2  
    PLAYER_OTHER_EVENTS = 4
```
