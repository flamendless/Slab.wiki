##### Table of Contents
* [Check Box](#Check-Box)
* [Options](#Options)

## Check Box
Check boxes are controls that will display an empty box with an optional label. The function will return true if the user has clicked on the box. The code is then responsible for updating the checked flag to be passed back into the function. Below is an example usage of this control.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.CheckBox(Checked, "Check Box") then
	Checked = not Checked
end

Slab.EndWindow()
```

[[Images/CheckBox/CheckBox_Basic.gif]]

## Options
Below is a possible list of options that can be passed into the check box.

|Option|Type|Description|
|:---:|---|---|
|Tooltip|String|Text to be displayed if the user hovers over the check box.|
|Id|String|An optional Id that can be supplied by the user. By default, the Id will be the label.|