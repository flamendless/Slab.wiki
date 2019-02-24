Slab offers a way to manage the drawing of controls through the cursor. Whenever a control is used, the cursor is automatically advanced based on the size of the control. By default, cursors are advanced vertically downward based on the control's height. However, functions are provided to move the cursor back up to the previous line or create an empty line to advance the cursor downward.
```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})

Slab.Text("X:")
Slab.SameLine()
if Slab.Input('X_Input', {Text = tostring(X), ReturnOnText = false, NumbersOnly = true}) then
	X = tonumber(Slab.GetInputText())
end

Slab.Text("Y:")
Slab.SameLine()
if Slab.Input('Y_Input', {Text = tostring(Y), ReturnOnText = false, NumbersOnly = true}) then
	Y = tonumber(Slab.GetInputText())
end

Slab.NewLine()
Slab.NewLine()

Slab.Text("Name:")
Slab.SameLine()
if Slab.Input('Name_Input', {Text = Name, ReturnOnText = false}) then
	Name = Slab.GetInputText()
end

Slab.EndWindow()
```

[[Images/Cursor/Cursor_Lines.png]]

There are future plans for allowing setting of the cursor position using absolute coordinates and window relative coordinates.