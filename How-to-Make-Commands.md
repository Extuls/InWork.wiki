This tutorial will walk you through the steps of making commands in this service. With the tools provided, making commands is very simple. In this tutorial, we will be making a simple kill command.

## Obtaining CommandService

Obtaining [CommandService](https://github.com/Extuls/InWork/wiki/CommandService) is simple once you have a reference to the suite. There are many different cases and scenarios where commands can be made and where the suite is located, but in this case we will be requiring it by ID from an external script.

```lua
--Obtain CommandService from the suite
local SuiteId = 0 --No ID to put here at the moment as the suite isn't finished yet
local Suite = require(SuiteId)() --Requiring the suite returns a function that needs to be ran to put in settings. Calling the function returns the suite
local CommandService = Suite:GetService("CommandService")
```

