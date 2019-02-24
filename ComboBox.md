##### Table of Contents
* [Combo Box](#Combo-Box)
* [Options](#Options)

## Combo Box
A combo box allows the user to select a single item from a list and display the selected item in the combo box. The list is only visible when the user is interacting with the control.
```lua
local Fruits = {"Apple", "Banana", "Orange", "Pear", "Lemon"}
local Selected = ""

Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.BeginComboBox('MyComboBox', {Selected = Selected}) then
	for I, V in ipairs(Fruits) do
		if Slab.TextSelectable(V) then
			Selected = V
		end
	end

	Slab.EndComboBox()
end

Slab.EndWindow()
```

[[Images/ComboBox/ComboBox_Basic.gif]]

## Options
There are a few options which can be configured to change the behavior of the Combo Box control.

|Option|Type|Description|
|:---:|---|---|
|Tooltip|String|Text that is rendered when the user hovers over this combo box.|
|Selected|String|Text that is displayed in the non-editable input box for this combo box.|