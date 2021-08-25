##### Table of Contents
* [Overview](#Overview)
* [API](#API)
	* [EnableDocks](#EnableDocks)
	* [DisableDocks](#DisableDocks)
	* [SetDockOptions](#SetDockOptions)
	* [WindowToDock](#WindowToDock)

## Overview
Slab offers the ability for windows to be docked to a particular side of the viewport. These docked windows will be rendered on top of other windows and can be resized based on the dock position. These docked windows can also be untethered and return to be a floating state.

[[Images/Dock/Dock_Example.gif]]

## API
Below is a list of functions associated with the Dock API.

### EnableDocks
Enables the docking functionality for a particular side of the viewport.

|Parameter|Type|Description|
|:---:|---|---|
|List|String/Table|A single item or list of items to enable for docking. The valid options are 'Left', 'Right', or 'Bottom'.|

### DisableDocks
Disables the docking functionality for a particular side of the viewport.

|Parameter|Type|Description|
|:---:|---|---|
|List|String/Table|A single item or list of items to disable for docking. The valid options are 'Left', 'Right', or 'Bottom'.|

### SetDockOptions
Set options for a dock type.

|Parameter|Type|Description|
|:---:|---|---|
|Type|String|The type of dock to set options for. This can be 'Left', 'Right', or 'Bottom'.|
|Options|Table|List of options that control how a dock behaves.|

|Option|Type|Description|
|:---:|---|---|
|NoSavedSettings|Boolean|Flag to disable saving a dock's settings to the state INI file.|

### WindowToDock
Programmatically set a window to a dock. Must be called within `BeginWindow` and `EndWindow`

|Parameter|Type|Description|
|:---:|---|---|
|Type|String|The type of dock to set the window on. This can be 'Left', 'Right', or 'Bottom'.|
