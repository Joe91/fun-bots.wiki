### BotEditor
You can use [Commands](https://github.com/Joe91/fun-bots/wiki/Commands) to manage the Bots. Additional you can open the Bot-Editor InGame when you press the **F12** key:

![BotEditor](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/Editor.png?raw=true)

### Settings
If you want to setup some bot configurations, you can use the InGame Settings:

![Settings](https://github.com/Joe91/fun-bots/blob/fun-bots-bizzi/Screenshots/Settings.png?raw=true)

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