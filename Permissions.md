Since the `Version 2.0.0` we had remove the old protection mode over an passwort (`Config.settingsPassword`).

Now, you can set permissions over RCON (You can use [ProCon](https://github.com/AdKats/Procon-1/releases) to connect with your GameServer).

To set your initial permissions, you must execute following RCON-Command:

> funbots.Permissions `<PlayerNameOrGuid>` `<PermissionName>`

For Example, if your **PlayerName** is `ExampleUser`:

> funbots.Permissions `ExampleUser` `*`

The `*` grant you access to all available options.

If you want to set only permissions for `ChatCommands`, you must explicitely add this Permission:

> funbots.Permissions `ExampleUser` `ChatCommands.*`

A Full list of Permissions can found here:

| *Permission Name*   	| *Decription*  	| 
|---	|---	|
|	**ChatCommands** |
|`ChatCommands.*`   	| Grant **all permissions** to **all** ChatCommands  	|
|`ChatCommands.Row`   	| Access to `!row` ChatCommand  	|
|`ChatCommands.Tower`   	| Access to `!tower` ChatCommand  	|
|`ChatCommands.Grid`   	| Access to `!grid` ChatCommand  	|
|`ChatCommands.Mimic`   	| Access to `!mimic` ChatCommand  	|
|`ChatCommands.Mirror`   	| Access to `!mirror` ChatCommand  	|
|`ChatCommands.Static`   	| Access to `!static` ChatCommand  	|
|`ChatCommands.SpawnLine`   	| Access to `!spawnline` ChatCommand  	|
|`ChatCommands.SpawnWay`   	| Access to `!spawnway` ChatCommand  	|
|`ChatCommands.SpawnBots`   	| Access to `!spawnbots` ChatCommand  	|
|`ChatCommands.Respawn`   	| Access to `!respawn` ChatCommand  	|
|`ChatCommands.Shoot`   	| Access to `!shoot` ChatCommand  	|
|`ChatCommands.SetBotKit`   	| Access to `!setbotkit` ChatCommand  	|
|`ChatCommands.SetBotColor`   	| Access to `!setbotcolor` ChatCommand  	|
|`ChatCommands.SetAim`   	| Access to `!setaim` ChatCommand  	|
|`ChatCommands.ShootBack`   	| Access to `!shootback` ChatCommand  	|
|`ChatCommands.AttackMelee`   	| Access to `!attackmelee` ChatCommand  	|
|`ChatCommands.StopAll`   	| Access to `!stopall` ChatCommand  	|
|`ChatCommands.Stop`   	| Access to `!stop` ChatCommand  	|
|`ChatCommands.KickPlayer`   	| Access to `!kickplayer` ChatCommand  	|
|`ChatCommands.Kick`   	| Access to `!kick` ChatCommand  	|
|`ChatCommands.KickTeam`   	| Access to `!kickteam` ChatCommand  	|
|`ChatCommands.KickAll`   	| Access to `!kickall` ChatCommand  	|
|`ChatCommands.Kill`   	| Access to `!kill` ChatCommand  	|
|`ChatCommands.KillAll`   	| Access to `!killall` ChatCommand  	|
|`ChatCommands.GetNodes`   	| Access to `!getnodes` ChatCommand  	|
|`ChatCommands.SendNodes`   	| Access to `!sendnodes` ChatCommand  	|
|`ChatCommands.Trace`   	| Access to `!trace` ChatCommand  	|
|`ChatCommands.TraceDone`   	| Access to `!tracedone` ChatCommand  	|
|`ChatCommands.ClearTrace`   	| Access to `!cleartrace` ChatCommand  	|
|`ChatCommands.ClearAllTraces`   	| Access to `!clearalltraces` ChatCommand  	|
|`ChatCommands.PrintTransform`   	| Access to `!printtrans` ChatCommand  	|
|`ChatCommands.TraceSave`   	| Access to `!tracesave` ChatCommand  	|
|	**UserInterface** (`F12`)	|
|`UserInterface.*`   	| Grant **all permissions** to **all** of the UserInterface  	|
|	|	|
|`UserInterface.BotEditor.*`   	| Grant **all permissions** to the **BotEditor** of the UserInterface  	|
|`UserInterface.BotEditor.SpawnEnemy`   	| Access to `Spawn Enemy Bots` Menu 	|
|`UserInterface.BotEditor.SpawnFriend`   	| Access to `Spawn Friend Bots` Menu 	|
|`UserInterface.BotEditor.KickAll`   	| Access to `Kick All` Menu 	|
|`UserInterface.BotEditor.KickTeam`   	| Access to `Kick Team` Menu 	|
|`UserInterface.BotEditor.KillAll`   	| Access to `Kill All` Menu 	|
|`UserInterface.BotEditor.ToggleRespawn`   	| Access to `Toggle Respawn` Menu 	|
|`UserInterface.BotEditor.ToggleAttack`   	| Access to `Toggle Attack` Menu 	|
|	|	|
|`UserInterface.WaypointEditor.*`   	| Grant **all permissions** to the **WaypointEditor** of the UserInterface  	|
|`UserInterface.WaypointEditor.Nodes.Client`   	| Access to `Client` Menu for `Loading` or `Save` Waypoint-Nodes	|
|`UserInterface.WaypointEditor.Nodes.Server`   	| Access to `Server` Menu for `Loading` or `Save` Waypoint-Nodes	|
|`UserInterface.WaypointEditor.View`   	| Access to `View` Menu	|
|`UserInterface.WaypointEditor.Tracing`   	| Access to `Tracing` Menu to `Start`/`Stop` Waypoint-Traces	|
|`UserInterface.WaypointEditor.TraceSaving`   	| Access to `Save Trace` Menu	|
|`UserInterface.WaypointEditor.SpawnBot`   	| Access to `Spawn Bot on Way` Menu	|
|`UserInterface.WaypointEditor.TraceClear`   	| Access to `Clear Trace` Menu	|
|`UserInterface.WaypointEditor.TraceReset`   	| Access to `Reset all Traces` Menu	|
|	|	|
|`UserInterface.Settings.*`   	| Grant **all permissions** to the **Settings** of the UserInterface 	|

## Revoke Permission
If you want to revoke an specific permission, you must put the **!** prefix to an `PermissionName`:

> funbots.Permissions `<PlayerNameOrGuid>` **!**`<PermissionName>`

For Example:

> funbots.Permissions `ExampleUser` `!ChatCommands.KickAll`

If you want to **revoke all permissions**, type only `!` as `PermissionName`:
> funbots.Permissions `ExampleUser` `!`

## List Permissions
If you want to display current permissions for a player, please type only the RCON-Command **without** an `PermissionName`:

> funbots.Permissions `<PlayerNameOrGuid>`

As Player, you can use the InGame `ChatCommand` `!permissions` to list all your granted permissions.

If you want to list all available stored permission, simly type `funbots.Permissions`.