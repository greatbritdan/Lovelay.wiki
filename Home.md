Welcome to the Lovelay wiki!

# Setup
To start you need to require the library, the require will return the Instance.
```lua
local ui = require("path.to.library.Lovelay")
```

In order to create any UI Elements you must setup and apply a style. You can do so using the Instance returned from require.
```lua
ui:CreateStyle("path.to.style.basic.lua","basic")
```

There are 2 ways you can apply a style, you can set to to auto apply when creating the style, or by calling the setStyle function
```lua
ui:CreateStyle("path.to.style.basic.lua","basic",true) -- (key, path, auto_apply)

-- or

ui:CreateStyle("path.to.style.basic.lua","basic")
ui:setStyle("basic")
```

And lastly, you need to setup a group that will hold the elements.
```lua
local group = ui:group()
```