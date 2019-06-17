##### Table of Contents
* [Overview](#Overview)
* [API](#API)
	* [IsMouseDown](#IsMouseDown)
	* [IsMouseClicked](#IsMouseClicked)
	* [IsMouseReleased](#IsMouseReleased)
	* [IsMouseDoubleClicked](#IsMouseDoubleClicked)
	* [IsMouseDragging](#IsMouseDragging)
	* [GetMousePosition](#GetMousePosition)
	* [GetMousePositionWindow](#GetMousePositionWindow)
	* [GetMouseDelta](#GetMouseDelta)
	* [IsControlHovered](#IsControlHovered)
	* [IsControlClicked](#IsControlClicked)
	* [GetControlSize](#GetControlSize)
	* [IsVoidHovered](#IsVoidHovered)
	* [IsVoidClicked](#IsVoidClicked)
	* [IsKeyDown](#IsKeyDown)
	* [IsKeyPressed](#IsKeyPressed)
	* [IsKeyReleased](#IsKeyReleased)

## Overview
Slab offers functions to query the user's input on a given frame. There are also functions to query for input on the most recently declared control. This can allow the implementation to use custom logic for controls to create custom behaviors.
```lua
Slab.BeginWindow('Interaction', {Title = "Interaction"})

Slab.Button("Button")
if Slab.IsControlHovered() then
	Slab.Text("Hovered")
else
	Slab.Text("Not Hovered")
end

Slab.EndWindow()
```

[[Images/Interaction/Interaction_Hovered.gif]]

## API
Below is a list of functions that queries for user input.

### IsMouseDown
Determines if a given mouse button is down.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the given button is down. False otherwise.|

### IsMouseClicked
Determines if a given mouse button changes state from up to down this frame.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the given button changes state from up to down. False otherwise.|

### IsMouseReleased
Determines if a given mouse button changes state from down to up this frame.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the given button changes state from down to up. False otherwise.|

### IsMouseDoubleClicked
Determines if a given mouse button has been clicked twice within a given time frame.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the given button was double clicked. False otherwise.|

### IsMouseDragging
Determines if a given mouse button is down and there has been movement.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the button is held down and is moving. False otherwise.|

### GetMousePosition
Retrieves the current mouse position in the viewport.

|Return|Description|
|---|---|
|Number, Number|The X and Y coordinates of the mouse position.|

### GetMousePositionWindow
Retrieves the current mouse position within the current window. This position will include any transformations added to the window such as scrolling.

|Return|Description|
|---|---|
|Number, Number|The X and Y coordinates of the mouse position within the window.|

### GetMouseDelta
Retrieves the change in mouse coordinates from the last frame.

|Return|Description|
|---|---|
|Number, Number|The X and Y coordinates of the delta from the last frame.|

### IsControlHovered
Checks to see if the last control added to the window is hovered by the mouse.

|Return|Description|
|---|---|
|Boolean|True if the last control is hovered, false otherwise.|

### IsControlClicked
Checks to see if the previous control is hovered and clicked.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if the previous control is hovered and clicked. False otherwise.|

### GetControlSize
Retrieves the last declared control's size.

|Return|Description|
|---|---|
|Number, Number|The width and height of the last control declared.|

### IsVoidHovered
Checks to see if any non-Slab area of the viewport is hovered.

|Return|Description|
|---|---|
|Boolean|True if any non-Slab area of the viewport is hovered. False otherwise.|

### IsVoidClicked
Checks to see if any non-Slab area of the viewport is clicked.

|Parameter|Type|Description|
|:---:|---|---|
|Button|Number|The button to check for. The valid numbers are: 1 - Left, 2 - Right, 3 - Middle.|

|Return|Description|
|---|---|
|Boolean|True if any non-Slab area of the viewport is clicked. False otherwise.|

### IsKeyDown
Checks to see if a specific key is held down. The key should be one of the love defined KeyConstant which the list can be found [here](https://love2d.org/wiki/KeyConstant).

|Parameter|Type|Description|
|:---:|---|---|
|Key|String|A love defined key constant.|

|Return|Description|
|---|---|
|Boolean|True if the key is held down. False otherwise.|

### IsKeyPressed
Checks to see if a specific key state went from up to down this frame. The key should be one of the love defined KeyConstant which the list can be found [here](https://love2d.org/wiki/KeyConstant).

|Parameter|Type|Description|
|:---:|---|---|
|Key|String|A love defined key constant.|

|Return|Description|
|---|---|
|Boolean|True if the key state went from up to down this frame. False otherwise.|

### IsKeyReleased
Checks to see if a specific key state went from down to up this frame. The key should be one of the love defined KeyConstant which the list can be found [here](https://love2d.org/wiki/KeyConstant).

|Parameter|Type|Description|
|:---:|---|---|
|Key|String|A love defined key constant.|

|Return|Description|
|---|---|
|Boolean|True if the key state went from down to up this frame. False otherwise.|