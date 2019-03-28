Buttons are simple controls which respond to a user's left mouse click. They are simple to add to a window and respond to a click.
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

There are some options that allow the user to control aspects of the button.

|Option|Type|Description|
|:---:|---|---|
|Tooltip|String|The tooltip to display when the user hovers over this button.|
|AlignRight|Boolean|Flag to push this button to the right side of the window.|