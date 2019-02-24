##### Table of Contents
* [Input](#Input)
* [Options](#Options)

## Input
The input control allows the user to enter in text into an input box. This control is similar to input boxes found in other applications. These controls can be configured to return true upon every text entered or only when the user presses the 'Return' key. Below are some examples of how this control can be used.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

Slab.Input('MyInput')

Slab.EndWindow()
```

[[Images/Input/Input_Basic.gif]]

The text of an input field can be stored to be referenced later. By default, the Input control will return true for every character entered.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.Input('MyInput', {Text = InputText}) then
	InputText = Slab.GetInputText()
end

Slab.EndWindow()
```

[[Images/Input/Input_GetText.gif]]

Input controls can also be set to only return true when the user presses the 'Return' key. If the control loses focus by either clicking outside the control or through other means, the text will be reverted back to what was previously used.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.Input('MyInput', {Text = InputText, ReturnOnText = false}) then
	InputText = Slab.GetInputText()
end

Slab.EndWindow()
```

[[Images/Input/Input_Return.gif]]

Input controls can also be configured to only accept numeric text.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

if Slab.Input('MyInput', {Text = tostring(Value), ReturnOnText = false, NumbersOnly = true}) then
	Value = tonumber(Slab.GetInputText())
end

Slab.EndWindow()
```

[[Images/Input/Input_Numbers.gif]]

## Options
There are a few options which can be configured to change the behavior of the Input control.

|Option|Type|Description|
|:---:|---|---|
|Tooltip|String|Text to be displayed if the user hovers over the Input box.|
|ReturnOnText|Boolean|Will cause this function to return true whenever the user has input a new character into the Input box. This is true by default.|
|Text|String|The text to be supplied to the input box. It is recommended to use this option when ReturnOnText is true.|
|BgColor|Table|The background color for the input box.|
|SelectColor|Table|The color used when the user is selecting text within the input box.|
|SelectOnFocus|Boolean|When this input box is focused by the user, the text contents within the input will be selected. This is true by default.|
|NumbersOnly|Boolean|When true, only numeric characters and the '.' character are allowed to be input into the input box. If no text is input, the input box will display '0'.|