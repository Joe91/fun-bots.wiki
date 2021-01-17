### BotEditor
You can use [Commands](https://github.com/Joe91/fun-bots/wiki/Commands) to manage the Bots. Additional you can open the Bot-Editor InGame when you press the **F12** key:

![BotEditor](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/Editor.png?raw=true)

### Settings
If you want to setup some bot configurations, you can use the InGame Settings:

![Settings](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/Settings.png?raw=true)

Otherwise change the values on the `ext/Shared/config.lua` file:
```lua
Config = {
    --general
    maxNumberOfBots = 32,           --maximum bots that can be spawned
    initNumberOfBots = 16,          --bots on levelstart
    spawnOnLevelstart = true,       --bots spawn on levelstart (if valid paths are available)
    maxRaycastDistance = 125,       --meters bots start shooting at player
    spawnDelayBots = 2.0,           --time till bots respawn, if respawn enabled
    botTeam = TeamId.Team2,         --default bot team
    botNewLoadoutOnSpawn = true,
    disableChatCommands = true,     --if true, no chat commands can be used
    respawnWayBots = true,          --bots on paths respawn if killed
    --shooting
    botFireDuration = 0.2,          -- the duration a bot fires
    botFirePause = 0.3,             -- the duration a bot waits after fire
    botMinTimeShootAtPlayer = 1.0,  -- the minimum time a bot shoots at one player
    botFireModeDuration = 5.0,      -- the minimum time a bot tries to shoot a player
    meleeAttackCoolDown = 3.0,      -- the time a bot waits before attacking with melee again
    attackWayBots = true,           -- bots on paths attack player

    --values that can be modified ingame. These are the startup settings
    fovForShooting = 270,           -- Degrees of FOV of Bot
    spawnInSameTeam = false,        -- Team the bots spawn in
    bulletDamageBot = 10,           -- damage of a bot with normal bullet
    bulletDamageBotSniper = 24,     -- damage of a bot with sniper bullet
    meleeDamageBot = 48,            -- damage of a bot with melee attack
    meleeAttackIfClose = true,      -- bot attacks with melee if close
    shootBackIfHit = true,          -- bot shoots back, if hit
    botAimWorsening = 0.0,          -- make aim worse: for difficulty: 0 = no offset (hard), 1 or even greater = more sway (easy). Restart of level needed
    botKit = "RANDOM_KIT",          -- see Kits
    botColor = "RANDOM_COLOR",      -- see Colors

    -- UI settings & language options
	settingsPassword = "BotAdmin",         -- if nil, disable it. Otherwise use a String with your password
    language = nil, --"de_DE",      -- de_DE as sample (default is english, when language file doesnt exists)

    --trace
    traceUsageAllowed = true,       -- if false, no traces can be recorded, deleted or saved
    maxTraceNumber = 15,            -- maximum number of traces in one level

    --don't change these values unless you know what you do
    traceDelta = 0.2,               -- update intervall of trace
    raycastInterval = 0.1,          -- update intervall of client raycasts
    botUpdateCycle = 0.1,           -- update-intervall of bots
    botAimUpdateCycle = 0.05,       -- = 3 frames at 60 Hz
    botBulletSpeed = 600,           -- speed a bullet travels ingame (aproximately)
    targetDistanceWayPoint = 0.5,   -- distance the bots have to reach to continue with next Waypoint
    targetHeightDistanceWayPoint = 2 -- distance the bots have to reach in height to continue with next Waypoint
}
```

### Authentication
By default, the Bot-Editor can be opened for all players. You've get an information if the Bot-Editor is not protected.

![No protection information](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/PasswordWarning.png?raw=true)

You can set an password InGame on the Settings or on the `ext/Shared/config.lua` file:

```lua
    -- UI settings & language options
    settingsPassword = nil,         -- if nil, disable it. Otherwise use a String with your password
```

**Example:** If you want to set `BotAdmin` as password, please set the value as an string:
> ```lua
> settingsPassword = "BotAdmin",
> ```

If an password is provided, you must enter these before you can use the Bot-Editor:

![Enter password](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/EnterPassword.png?raw=true)