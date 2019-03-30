##### Table of Contents
* [Overview](#Overview)

## Overview
Slab offers tool tips to be rendered over controls when specified. Not all controls are currently supported, by below will have an example with all controls that are supported.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

Slab.Button("Button", {Tooltip = "This is a button."})
Slab.CheckBox(false, "Check Box", {Tooltip = "This is a check box."})
if Slab.BeginComboBox('MyComboBox', {Tooltip = "This is a combo box."}) then
	Slab.EndComboBox()
end
Slab.Image('MyImage', {Path = "Slab/Internal/Resources/Textures/power.png", Tooltip = "This is an image."})
Slab.Input('MyInput', {Tooltip = "This is an input."})
if Slab.BeginTree('MyTree', {Tooltip = "This is a tree."}) then
	Slab.EndTree()
end

Slab.EndWindow()
```

[[Images/Tooltip/Tooltip_Controls.gif]]

The controls that are currently supported are:

* [Button](Button)
* [Check Box](CheckBox)
* [Combo Box](ComboBox)
* [Image](Image)
* [Input](Input)
* [Tree](Tree)