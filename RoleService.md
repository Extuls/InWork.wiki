RoleService provides the ability for commands to be locked behind given roles, rather than admin levels. Where admin levels are less flexible, roles make up for this. For example, if a command is available to players with admin level 1, it is available to anyone with a higher admin level too. This assumes that type of behavior suits the environment of the place, though this isn't always the case.

So here's roles. With roles, you can make a plugin easily modify the roles of players. RoleService allows you as a developer to give and take roles from users at any given point in a live server. The roles you give can also be set to save or to only last up until the player leaves. When tying roles to group ranks, it is advised you only give roles temporarily in servers.

A guide to using RoleService will be written in the future. For now, here's a quick reference of its API.

## API

### Functions

| Return type | Name | Description |
| ---: | --- | --- |
| **bool** | **PlayerHasRole** ( **Player** player, **str** roleName, **RoleType** *roleType* ) | Returns whether or not the given player has the given role. roleType is optional and can be either `"Perm"` or `"Temp"`. If you don't provide the role, it will tell you whether the user has the role permanently or temporarily, or if they don't have it at all. |
| **table** | **GetRoles** ( **Player** player ) | Returns the player's roles. |
| **nil** | **GiveRole** ( **Player** player, **str** roleName, **RoleType** roleType ) | Gives a role to a player. roleType defines whether the given role is permanent or temporary. |
| **nil** | **TakeRole** ( **Player** player, **str** roleName, **RoleType** roleType ) | Takes a role away from a player. roleType defines whether it is taking the role from the player's permanent roles or temporary roles. |