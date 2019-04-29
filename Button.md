##### Table of Contents
* [Overview](#Overview)
* [API](#API)
	* [Button](#Button)

## Overview

Buttons are simple controls which respond to a user's left mouse click. Buttons will simply return true when they are clicked.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.Button("My Button") then
	ButtonPressed = true
end

if ButtonPressed then
	Slab.Text("Button was pressed!")
end

Slab.EndWindow()
```

[[Images/Button/Button_Window.gif]]

## API
Below is a list of functions associated with the Button API.

### Button
Adds a button to the active window.

|Parameter|Type|Description|
|:---:|---|---|
|Label|String|The label to display on the button.|
|Options|Table|List of options for how this button will behave.|
|ExpandW|Boolean|Expands the button to fit the contents of the window.|
|Rounding|Number|Amount of rounding to apply to the corners of the button.|
|Invisible|Boolean|Don't render the button, but keep the behavior.|
|W|Number|Override the width of the button.|
|H|Number|Override the height of the button.|

|Option|Type|Description|
|:---:|---|---|
|Tooltip|String|The tooltip to display when the user hovers over this button.|
|AlignRight|Boolean|Flag to push this button to the right side of the window.|

|Return|Description|
|---|---|
|Boolean|Returns true if the user clicks on this button.|