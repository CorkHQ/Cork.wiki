> **⚠️ Warning**<br>
> This wiki only applies to 1.x.x (Alcântara), documentation for the C++ version will be available elsewhere shortly.

To alter settings on Cork it's as easy as editing the `~/.config/cork/settings.json` file!

# Values
## Cork
The `cork` section alters behaviour specific to Cork itself.
|Value|Description|
|-|-|
|`splash`|Controls whether ot not the splash screen is shown|
|`loglevel`|Controls how informative the log file is. Valid values are `debug` and `info`|
|`launcher`|Defines what should be used as a launcher for Cork, can be used in conjuction with `gamemoderun` or `gamescope`|
|`environment`|A table of environment values always defined by Cork|

## Wine
The `wine` section alters behaviour specific to non-NT platforms which require the use of the Wine compatibility layer.
|Value|Description|
|-|-|
|`dist`|Path to folder containing the Wine build desired, if empty, the system install is used.|
|`type`|Type of Wine being used. Valid options are `wine` and `proton`|
|`environment`|A table of environment values defined when Wine is in use|

## Roblox
The `roblox` section alters Roblox-related behaviour.
|Value|Description|
|-|-|
|`channel`|Controls the version channel being used|

### Player
The `player` section inside of `roblox` alters Player specific behaviour.
|Value|Description|
|-|-|
|`prelauncher`|Appended before the launcher|
|`postlauncher`|Appended after the launcher|
|`version`|If not empty, forces a specific version of Roblox|
|`environment`|A table of environment values defined when the Player is running|
|`remotefflags`|URL containing a list of FFlags to use|
|`fflags`|A table of FFlags to use|

### Studio
The `studio` section inside of `roblox` alters Studio specific behaviour.
|Value|Description|
|-|-|
|`prelauncher`|Appended before the launcher|
|`postlauncher`|Appended after the launcher|
|`version`|If not empty, forces a specific version of Roblox|
|`environment`|A table of environment values defined when the Studio is running|