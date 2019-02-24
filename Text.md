##### Table of Contents
* [Text](#Text)
* [Text Selectable](#Text-Selectable)
* [Text Formatted](#Text-Formatted)
* [Text Options](#Text-Options)
* [Text Formatted Options](#Text-Formatted-Options)

## Text
Text controls displays text on the current window. Slab currently offers three ways to control the text. Examples of each can be found below.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

Slab.Text("Hello World")

Slab.EndWindow()
```

[[Images/Text/Text_Basic.png]]

## Text Selectable
Selectable text will respond to user input. This is useful for building lists within the window.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

for I = 1, 10, 1 do
	if Slab.TextSelectable("Selectable Text " .. I) then
		Selected = I
	end
end

Slab.Separator()

if Selected == 0 then
	Slab.Text("No item selected.")
else
	Slab.Text("Selected Text " .. Selected)
end

Slab.EndWindow()
```

[[Images/Text/Text_Selectable.gif]]

## Text Formatted
Text can also be wrapped and aligned within the contents of the window. It will automatically adjust the wrapping as the window size changes.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window", AutoSizeWindow = false})

Slab.Textf("Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut" ..
	" labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi " .. 
	"ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum " ..
	"dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.")

Slab.EndWindow()
```

[[Images/Text/Text_Formatted.gif]]

## Text Options
Texts have a few options that can be set to affect the displaying of the text.

|Option|Type|Description|
|:---:|---|---|
|Color|Table|The color to render the text.|
|Pad|Number|How far to pad the text from the left side of the current cursor position.|
|IsSelectable|Boolean|Whether this text is selectable using the text's Y position and the window X and width as the hot zone.|
|IsSelectableTextOnly|Boolean|Only available if IsSelectable is true. Will use the text width instead of the window width to determine the hot zone.|
|IsSelected|Boolean|Forces the hover background to be rendered.|
|SelectOnHover|Boolean|Returns true if the user is hovering over the hot zone of this text.|
|HoverColor|Table|The color to render the background if the IsSelected option is true.|

## Text Formatted Options
Formatted Text has its own set of options as well.

|Option|Type|Description|
|:---:|---|---|
|Color|Table|The color to render the text.|
|W|Number|The width to restrict the text to. If this option is not specified, then the window width is used.|
|Align|String|The alignment to use for this text. For more information, refer to the love documentation at https://love2d.org/wiki/AlignMode. Below are the available options:<br>center: Align text center.<br>left: Align text left.<br>right: Align text right.<br>justify: Align text both left and right.|