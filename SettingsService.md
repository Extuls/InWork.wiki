SettingsService is primarily used internally, though is exposed to plugins and scripts. It is highly recommended not to modify any settings in your plugins, as it may provide a lesser experience to the players of the game and the owner of the game.

## API

### Functions

| Return Type | Name | Function |
| ---: | --- | --- |
| **variant** | **GetGlobalSetting** ( **str** settingName ) | Returns the global setting value of the given name. |
| **nil** | **SetGlobalSetting** ( **str** settingName, **variant** settingValue ) | Sets the given setting to the given value. Note that settings have specific data types they require. A reference will be put here later. |
| **variant** | **GetPlayerSetting** ( **Player** player, **str** settingName ) | Returns the value of the player's setting for the given name. |
| **nil** | **SetPlayerSetting** ( **Player** player, **str** settingName, **variant** settingValue ) Sets the given player setting to the given value. Note that settings have specific data types they require. A reference will be put here later. |