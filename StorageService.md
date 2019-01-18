StorageService acts as a gate to data stores for this service's internals. StorageService should be utilized by both the internal parts of the script and plugins to ensure low data store usage. When the service and all plugins follow this rule, the script guarantees a maximum of `(1*numberOfPlayersInServer) + 1` SetAsync calls per minute.

## API

### Functions

| Return Type | Name | Function |
| ---: | --- | --- |
| **variant** | **GetGlobalData** ( **str** dataKey ) | Returns the global value saved to the given key. |
| **nil** | **SetGlobalData** ( **str** dataKey, **variant** setData) | Saves the given value to the given key. |
| **variant** | **GetPlayerData** ( **Player** player, **str** dataKey ) | Returns the player's value saved to the given key. |
| **nil** | **SetPlayerData** ( **Player** player, **str** dataKey, **variant** setData ) | Saves the given value to the player's data storage. |
| **nil** | **SetDataForUserId** ( **int** userId, **str** dataKey, **variant** setData) | Saves the given value to the given user ID's data storage. Useful for changing data of players who are not in the server. It's important to note that this data will be overwritten if the given player is in another server and changes their data before the data save/load cycle comes around in their server after you change their data. If the player of the given user ID is in the server this is called from, the function will automatically utilize the SetPlayerData function instead of going through this one. This saves a data store call from occurring, as well as sets the player's data instantly. |