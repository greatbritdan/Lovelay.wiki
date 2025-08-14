The Instance is the heart of the UI Library, this manages all of the elements globally.

You can not create multiple instances, only one is returned when the library is loaded by require.
```lua
local ui = require("path.to.library.Lovelay")
```

# Core Functions
These are functions that should be called from their relevant love counterparts.

`Instance:Update(deltaTime)` > called from love.update

`Instance:Draw(debug)` > called from love.draw, enable debug to see a debug view of the bounding boxes and margins of elements and their content.

`Instance:Mousepressed(x,y,button)` > called from love.pressed

`Instance:Mousereleased(x,y,button)` > called from love.mousereleased

`Instance:Wheelmoved(scrollx, scrolly)` > called from love.wheelmoved

`Instance:Keypressed(key)` > called from love.keypressed

`Instance:Textinput(text)` > called from love.textinout

# Public Functions
These functions are designed to be called and utilized by the user of the Library

## `Instance:SetScale(scale)`
Sets the scale of the UI, will scale up the UI drawn as well as adjust mouse input.
> scale (number) - the scale multiplier, default is `1`

## `Instance:SetUnit(unit)`
Sets the unit size used as the default size value for various elements.
> unit (number) - the unit scale, default is `16`

## `Instance:NewStyle(path,key,also_apply)`
Creates a new style from a file. For more info see Style.
> path (string) - the path to the file, the file must be a valid lua file that returns a table.

> key (string) - the key for the style, this can be used later to set the style.

> also_apply (boolean) - when creating the style, if the style should also be set as the current style

## `Instance:SetStyle(key)`
Sets the current style from a key.
> key (string) - the key for the style, this was set when created.