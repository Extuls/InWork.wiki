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
--Setting up the properties of our kill command in a dictionary
local KillCommandProperties = {}
KillCommandProperties.Name = "Kill"
KillCommandProperties.RequiredAdminLevel = 1
```

The next two properties are more complex to understand than those two, so let's walk through them one at a time.

### ParameterTypes

First we want to look at ParameterTypes. This property effects what type of data is given to the function of the command when a player chats. By setting these parameter types, the script will know on its own what it is looking for, and what to pass in. A table of parameter types can be found on the [Types and Classes] page.

To clarify before continuing, our usage of this command will be `:kill player`, so what we want is a parameter type which will effect players depending on which name we put in. When looking at parameter types, there are 8 which may seem fitting, and picking on is very simple and depends on your case. in this case, we will be using `filtered_characters`.

Why `filtered_characters` though? Well, right off the bat we want to kill the humanoid inside the player's character, so that eleminated all of the parameter types which effect players. Though we could get characters from the players, using a character parameter type does that for us. Next, we want our command to work on as many players we mention in the command, so we can cross out `character` and `filtered_character` as those only give one single character rather than multiple characters in a table. Finally, we choose `filtered_characters` over `characters` because we do not want the command to effect anyone of the same admin level or higher as the one casting the command.

When making the parameter types, it's important to remember to surround the parameter types in `:`. Here is our code.

```lua
KillCommandProperties.ParameterTypes = ":filtered_characters:"
```

### RunFunction

Finally, here is where we program our command. The function of the command is the main focus, where our command will finally come to work. Instead of giving the code last, I want to give the code first and then explain what is happening in it.

```lua
KillCommandProperties.RunFunction = function(playerData, characters)
	for i = 1, #characters do
		local character = characters[i]
		character:BreakJoints()
	end
end
```

At the start, we are adding the run function as we did with all other properties, so let's skip ahead to the parameters.

Our first parameter is playerData. When the script runs commands, it always sends in the first argument as a dictionary of data pertaining to the character. This argument will always exist, so don't expect your first parameter to receive data from the first parameter type the command has. Our second parameter is characters, and that will receive a table of characters from our `filtered_characters` parameter type who will be effected by the command. This table can have 0 entries, or as many players that are in the server depending on the conditions.

Inside our function, we place no checks to make sure this table exists. The reason for that, is that under normal circumstances this table *will* exist. The only cases where the command may run without it is if a plugin runs the command directly, or any other script in your place does. But in most (and hopefully all of your) cases this will never throw an error, and isn't worth writing the checks.

## Creating the command

Now that we have all our data for the command and we have a reference to CommandService, we can create the command with one final line of code.

```lua
CommandService:Create(KillCommandProperties)
```

Like that, we have made a kill command.

## Final code

```lua
--Obtain CommandService from the suite
local SuiteId = 0 --No ID to put here at the moment as the suite isn't finished yet
local Suite = require(SuiteId)() --Requiring the suite returns a function that needs to be ran to put in settings. Calling the function returns the suite
local CommandService = Suite:GetService("CommandService")

--Setting up the properties of our kill command in a dictionary
local KillCommandProperties = {}
KillCommandProperties.Name = "Kill"
KillCommandProperties.RequiredAdminLevel = 1
KillCommandProperties.ParameterTypes = ":filtered_characters:"
KillCommandProperties.RunFunction = function(playerData, characters)
	for i = 1, #characters do
		local character = characters[i]
		character:BreakJoints()
	end
end

--Create the command
CommandService:Create(KillCommandProperties)
```