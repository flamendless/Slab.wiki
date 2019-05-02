##### Table of Contents
* [Overview](#Overview)

## Overview
This is a utility function that will iterate through the given table and create controls and manage the changes made to the values.
```lua
local Properties =
{
	String = "Hello World",
	Number = 0.3,
	Boolean = true,
}

Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

Slab.Properties(Properties)

Slab.EndWindow()
```

[[Images/Properties/Properties_Basic.png]]

In version 0.1.0, this function will only do a shallow traversal over the table. There are plans to do a deep traversal through the table with properties put under a proper tree structure for display.

## API
Below is a list of functions associated with the Properties API.

### Properties
Iterates through the table's key-value pairs and adds them to the active window. This currently only does a shallow loop and will not iterate through nested tables.

|Parameter|Type|Description|
|:---:|---|---|
|Table|Table|The list of properties to build widgets for.|