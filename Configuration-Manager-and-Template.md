BLA BLA BLA


# Data
BLA BLA BLA 

### Category structure
| String | Type | Description | Required |
| ------------- | ------------- | ------------- | ------------- |
| enabled | bool | -  | YES |
| id | string | Content Cell  | YES |

### Item structure
| String | Type | Description | Required |
| ------------- | ------------- | ------------- | ------------- |
| enabled | bool | -  | YES |
| id | string | Content Cell  | YES |
| minVer | int | Content Cell  | NO - Only applies when provided |
| maxVer | int | Content Cell  | NO - Only applies when provided |


# Example
```lua
ConfigTemplate = {
    AUTO_UPDATER = {
        enabled = true, -- When false, it'll still be created but cannot be modified by the end-user.
        id = "auto_updater", -- A label used for languageId but also internal stuff

        -- Is the auto updater to check for newer versions enabled?
        ENABLED_VERSION = {
            enabled = true,
            labelId = "check_update",
            minVersion = 1 -- The minimum required version (Registry.VERSION.VERSION_ID) version. If the client is running a version below this it won't be added to the database or be visible.
            maxVersion = 3 -- The maximum required version, used for deprecation (eg. if a user is running version 5, it'll remove it from the database).
            val = {
            }

         } 
    }
}
```