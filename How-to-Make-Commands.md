This tutorial will walk you through the steps of making commands in this service. With the tools provided, making commands is very simple. In this tutorial, we will be making a simple kill command.

## Obtaining CommandService

Obtaining [CommandService](https://github.com/Extuls/InWork/wiki/CommandService) is simple once you have a reference to the suite. There are many different cases and scenarios where commands can be made and where the suite is located, but in this case we will be requiring it by ID from an external script.

```lua
--Obtain CommandService from the suite
local SuiteId = 0 --No ID to put here at the moment as the suite isn't finished yet
local Suite = require(SuiteId)() --Requiring the suite returns a function that needs to be ran to put in settings. Calling the function returns the suite
local CommandService = Suite:GetService("CommandService")
```

## Setting up our command for creation

Commands have several properties which can be found on the [Types and Classes](https://github.com/Extuls/InWork/wiki/Types-and-Classes) page. Setting these properties is done when the command is created. To decide the properties, you must make a dictionary in which the indexes are the names of the properties. The properties which we will be focusing on for our kill command are `Name`, `ParameterTypes`, `RequiredAdminLevel` and `RunFunction`.

Some of this from here should be self explanatory, so let's set up our properties. We want our kill command to only be usable by admins, but all admins, so the admin level will be 1.

```lua
--Setting up the properties of our kill command in a dictionary.
local KillCommandProperties = {}
KillCommandProperties.Name = "Kill"
KillCommandProperties.RequiredAdminLevel = 1
```

The next two properties are more complex to understand than those two, so let's walk through them one at a time.

First we want to look at ParameterTypes. This property effects what type of data is given to the function of the command when a player chats. By setting these parameter types, the script will know on its own what it is looking for, and what to pass in. A table of parameter types can be found on the [Types and Classes] page.