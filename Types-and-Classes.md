# Types

Several pages on this wiki will use custom types such as 'AdminType' or 'BanType' which don't exist both in Lua and on Roblox. These types exist to be an easy reference at what to feed functions. For example, if a function wants one argument to be 'AdminType', this means you give it a string of either 'Perm' or 'Temp'.

### AdminType

AdminType can be any of the following strings
* Perm
* Temp

### BanType

BanType can be any of the following strings
* Perm
* Temp
* Timed

### RoleType

RoleType can be any of the following strings.
* Perm
* Temp

### ParameterType

ParameterTypes are used in Commands to signify the data the command is looking for. This saves a lot of work for the developer making commands from having to write more code for each command. For example, if a command's ParameterTypes property is set to `":players:"`, and the command has the usage `"respawn"`, then the internal plugin which runs commands on chat will know that when an admin chats `:respawn bob,billy,joe` that bob, billy, and joe are players to look for and pass in as an argument to the command's function.

All ParameterTypes should be surrounded by `:`'s, such as `ParameterTypes = ":players: :characters: :onoff:"`

| ParameterType | Function |
| --- | --- |
| players | Gets a list of players |
| characters | Gets a list of characters |
| player | Gets one player |
| character | Gets one character |
| filtered_players | Gets a list of players lower than the admin level of the one using the command. Functions the same as `players` if the place has NegativeCommandEffects on |
| filtered_characters | Gets a list of characters lower than the admin level of the one using the command. Functions the same as `characters` if the place has NegativeCommandEffects on |
| filtered_player | Gets one player lower than the admin level of the one using the command. Functions the same as `player` if the place has NegativeCommandEffects on |
| filtered_character | Gets one character lower than the admin level of the one using the command functions the same as `character` if the place has NegativeCommandEffects on |
| onoff | Gets 'on' or 'off' from the player's chat and turns it into a boolean. 'on' is true and 'off' is false |
| number | Gets a number |
| text | Gets a string of what the player gave as the argument |
| ~~color~~ | ~~Gets a Color3~~ This parameter type will be added in the future. |


# Classes

In this script, there are custom classes. Though technically the Services could be included here, they won't be as they have their own very descriptive pages. This page exists only to serve as a quick reference for types and classes, so here are *some* of the classes in the script.

### Command

Properties written in *italics* are optional.

##### Properties
| Name | Type | Function |
| --- | --- | --- |
| *FilterFromChatLog* | bool | Indicates whether or not this command will filtered from script's chat log. |
| *FilterFromCommandLog* | bool | Indicates whether or not this command will be filtered from the script's command log. |
| Name | string | The name of the command. |
| ParameterTypes | string | The types of parameters (such as `:players:`) which the command uses. |
| *Prefix* | string | A one character string defining the command's prefix. This prefix overrides both the default prefix for the place, as well as the player's choice of prefix. |
| RequiredAdminLevel | int | The admin level required to use the command. |
| RunFunction | function | The function of the command. |
| UsageDisplay | string | A custom usage which can be used instead of auto-generated usage for command lists. Example: `UsageDisplay = "command [argument] [argument]"`. Note that prefixes will still be added before this custom usage when displaying command lists. |

##### Functions
| Return Type | Name | Function |
| ---: | --- | --- |
| **bool** | **HasRole** ( **str** roleName ) | Returns whether or not the command gives access to the given role. |
| **nil** | **AddRoles** ( **str** roleName, ... ) | Adds the given roles to the command's role access list. |
| **nil** | **RemoveRoles** ( **str** roleName, ... ) | Removes the given roles from the command's role access list. |
| **bool** | **HasUsage** ( **str** usageName ) | Returns whether or not the command has the given usage. |
| **nil** | **AddUsage** ( **str** usageName, ... ) | Adds the given usage to the command's usage. |
| **nil** | **RemoveUsage** ( **str** usageName, ... ) | Removes the given usage from the command's usage. |
| **nil** | **Run** ( ... ) | Runs the command. It is not recommended to use this function directly unless you are well informed of how the script runs commands' RunFunctions, and know what arguments the command requires. |