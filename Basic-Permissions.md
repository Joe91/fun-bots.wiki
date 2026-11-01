## Managing a user's permission
*At this time, you can only manage someone's permissions using [Procon](https://docs.veniceunleashed.net/hosting/rcon/).*

You can also ignore the permissions completely with the setting `IgnorePermissions` (in the settings or [Config.lua](https://github.com/Joe91/fun-bots/blob/master/ext/Shared/Config.lua)): then everyone can do everything. The comm-rose actions of the bots are open to all players as long as `AllowCommForAll` is on (default).

When in Procon, you need to open the console to enter commands.

![image](https://user-images.githubusercontent.com/57008952/124307776-96eb0b00-db68-11eb-9076-8d39d532fc76.png)

### Awarding permission to a user
You can give someone permission to do a certain action (see [the list of permissions](#list-of-permissions)). In the console enter `funbots.Permissions <player name> <permission name>`.

![image](https://user-images.githubusercontent.com/57008952/124308038-f34e2a80-db68-11eb-9453-0eb4fb24c90a.png)

Running this command will allow the user `Firjen` to have access to **all commands and settings** (not recommended).

### List the permissions
`funbots.Permissions` without arguments lists all players with permissions, `funbots.Permissions <player name>` the permissions of that player. In the game, a player can see their own permissions with the chat command `!permissions`.

### Removing permission from a user
`funbots.Permissions <player name> !<permission name>` revokes one permission (the exclamation mark revokes it), `funbots.Permissions <player name> !` revokes all of them.

### Keeping permissions on an upgrade
The permissions are stored in `mod.db`. Export them with the fun-bots-helper (*Settings → Export*) and import them into the new version, see [Upgrading](https://github.com/Joe91/fun-bots/wiki/Upgrade).

## List of permissions
The following permissions are available. A group with `.*` (e.g. `ChatCommands.*`, `UserInterface.*`) grants all permissions in it.

| *Permission Name* | *Description* |
|---	|---	|
| **ChatCommands** | see [Commands](https://github.com/Joe91/fun-bots/wiki/Basic-Commands) for what each command does |
| `ChatCommands` | Debug commands (`!serverraycasts`, `!objectives`, ...) |
| `ChatCommands.Row`, `.Tower`, `.Grid` | `!row`, `!tower`, `!grid` |
| `ChatCommands.Mimic`, `.Mirror`, `.Static` | `!mimic`, `!mirror`, `!static` |
| `ChatCommands.SpawnWay`, `.SpawnBots` | `!spawnway`, `!spawnbots` |
| `ChatCommands.SpawnLine` | (no command at the moment) |
| `ChatCommands.Respawn`, `.Shoot`, `.ShootBack`, `.AttackMelee` | `!respawn`, `!shoot`, `!shootback`, `!attackmelee` |
| `ChatCommands.SetBotKit`, `.SetBotColor`, `.SetAim` | `!setbotkit`, `!setbotcolor`, `!setaim` |
| `ChatCommands.Stop`, `.StopAll` | `!stop`, `!stopall` |
| `ChatCommands.Kick`, `.KickPlayer`, `.KickTeam`, `.KickAll` | `!kick`, `!kickplayer`, `!kickteam`, `!kickall` |
| `ChatCommands.Kill`, `.KillAll` | `!kill`, `!killall` |
| `ChatCommands.Trace`, `.TraceDone`, `.ClearTrace`, `.ClearAllTraces`, `.TraceSave`, `.PrintTransform` | `!trace`, `!tracedone`, `!cleartrace`, `!clearalltraces`, `!tracesave`, `!printtrans` |
| `ChatCommands.GetNodes`, `.SendNodes` | (not used at the moment) |
| **UserInterface** (<kbd>F12</kbd>) | |
| `UserInterface` | Opening the fun-bots menu (needed for all permissions below) |
| `UserInterface.BotEditor.Spawn` | Spawning bots |
| `UserInterface.BotEditor.KickAll`, `.KickTeam`, `.KillAll` | Kicking / killing bots |
| `UserInterface.BotEditor.ToggleOption` | Toggling options (respawn, attack, ...) |
| `UserInterface.WaypointEditor` | Editing paths in the node editor |
| `UserInterface.WaypointEditor.View` | View options of the node editor (e.g. showing the spawns) |
| `UserInterface.WaypointEditor.Tracing` | Recording, saving and clearing a trace |
| `UserInterface.WaypointEditor.SaveLoad` | Saving and loading all paths of the level on the server |
| `UserInterface.WaypointEditor.Reset` | Removing all traces |
| `UserInterface.Settings` | The settings |
| **Comm** | |
| `Comm` | The comm-rose actions of the bots (only needed with `AllowCommForAll` off) |

## Versions below 2.0.0.0
If you are running a fun-bots version lower than 2.0.0.0, you do not have the permissions yet. A password is required in order to open the fun-bots editor.

You can view and edit this password in `/ext/Shared/Config.lua` by editing the value `SettingsPassword`, see [this example](https://github.com/Joe91/fun-bots/blob/V1.7.1.5/ext/Shared/Config.lua#L116).

Restart your server after editing this value.
