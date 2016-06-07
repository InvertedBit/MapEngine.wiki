# Shell commands

## Engine management

|Command|Description|
|-------|-----------|
|engine.shutdown|Shuts the engine down|
|engine.reload|Reload the engine from scratch|
|engine.pause|Pause the engine|

## Config management

|Command|Description|
|-------|-----------|
|config.load <name>|Loads the config from the specified file (<name>.conf)|
|config.set <name> <value>|Sets the value of the specified config option|
|config.get <name>|Prints the value of the specified config option|
|config.save <name>|Saves the current config options to specified file (<name>.conf)|
|config.clear|Clears all loaded config options|

## Map management

|Command|Description|
|-------|-----------|
|map.load <name>|Loads the map from the specified file (<mapdir>/<name>.map)|
|map.new <width> <height>|Creates a new map with the specified dimensions|
|map.save <name>|Saves the current map to specified file (<mapdir>/<name>.map)|
|map.delete|Deletes the currently loaded map|
