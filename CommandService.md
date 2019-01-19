CommandService is one of the central features of this whole system. With CommandService, developers are given the ability to make commands in a live server through service plugins, or through external scripts. With easy-to-make commands, developers can spend less time making their own systems to test their environments, and more time developing their games.

This page will give you a rundown of how to utilize CommandService at some point, though for now it only serves as a quick reference for the development of the service.

## API

### Functions

| Return type | Name | Description |
| ---: | --- | --- |
| **Command** | **Create** ( **dictionary** commandOptions ) | Takes a dictionary of command options to create the command with. A link to a reference to help with this will be provided later on |
| **table** | **GetListOfCommands** ( ) | Returns a list of all commands created through CommandService. Note that these commands are all still in command form, and must be formatted into strings manually. Commands cannot be JSONEncoded, and therefore cannot be saved to data stores, passed over remotes or passed over bindables. |
| **Command** | **GetCommandByName** ( **str** commandName ) | Returns a command by its `Name` property. If no command is found, this function will return nil. |
| **Command** | **GetCommandByUsage** ( **str** commandUsage ) | Returns the first command registered which currently has the given command usage. If no command is found, this function will return nil. |
| **Command** | **GetCommandWithConditions** ( **dictionary** conditions ) | This function is very useful for getting a command which can be used by a specific player. A link to a reference to help with this will be provided later on. |
| **bool**, **table** | **GetArgumentsForParameters** ( **Player** player, **string** parameterTypes, **string** argumentText ) | Returns the success of the function and a table of arguments for giving to a command based on its parameter types. |