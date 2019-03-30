##### Table of Contents
* [Overview](#Overview)
* [API](#API)
	* [Separator](#Separator)

## Overview
Separators are useful for splitting up controls from each, adding some spacing between them. Below are examples of spacing within a window and spacing within a context menu.

```lua
Slab.BeginWindow('MyFirstWindow', {Title = "My First Window"})
Slab.Text("Hello World")
Slab.Separator()
Slab.Text("Foo Bar")
Slab.Button("Button 1")
Slab.Separator()
Slab.Button("Button 2")
Slab.EndWindow()
```

[[Images/Separator/Separator_Window.png]]

```lua
if Slab.BeginContextMenuWindow() then
	Slab.MenuItem("Menu Item 1")
	Slab.MenuItem("Menu Item 2")
	Slab.Separator()
	Slab.MenuItem("Menu Item 3")
	Slab.Separator()
	Slab.MenuItem("Menu Item 4")

	Slab.EndContextMenu()
end
```

[[Images/Separator/Separator_Menu.png]]

## API
Below is a list of functions associated with the Separator API.

### Separator
This functions renders a separator line in the window.