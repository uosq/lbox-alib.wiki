A 'window' can be used to make it easier to position buttons, sliders, etc.

# How to use
```lua
local theme = alib.theme("Verdana", 12, alib.rgb(255,255,255,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local window = alib.window.create(
        name = name,
        x = x, y = y, width = width, height = height,
        theme = theme,
        enabled = true,
        children = {},
)
```
## Example
```lua

local theme = alib.theme("Verdana", 12, alib.rgb(255,255,255,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local window = alib.window.create(
   'main window', -- the window name
   300, 400, 500, 300, -- x, y, width, height
   theme, -- the theme
)

```

## How to render (using example above)
You can render it once with ``.render(window)`` like this
```lua
alib.window.render(window)
```
or inside a callback
```lua
callbacks.Register("Draw","something",function()
    alib.window.render(window)
end)
```

## Properties
``name`` - is the name

``x`` is the X coordinate

``y`` is the Y coordinate

``width`` is the horizontal size

``height`` is the vertical size

``theme`` is the theme of the window

## Functions
```lua
alib.window.render(window) -- renders the window but only it
alib.window.getchildren(window) -- returns all buttons,checkboxes, etc; that has this window as a parent
```