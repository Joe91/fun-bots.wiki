>  # **WARNING**
>  ## **THIS CONFIGURATION WILL BE DEPRECATED!**
> 
>  Take a look into [Permissions](https://github.com/Joe91/fun-bots/wiki/Permissions), this Feature will be used in the next main release!

By default, the Bot-Editor can be opened for all players. You've get an information if the Bot-Editor is not protected.

![No protection information](https://github.com/Joe91/fun-bots/blob/master/Screenshots/Auth/PasswordWarning.png?raw=true)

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

![Enter password](https://github.com/Joe91/fun-bots/blob/master/Screenshots/Auth/EnterPassword.png?raw=true)