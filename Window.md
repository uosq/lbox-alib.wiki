A 'window' can be used to make it easier to position buttons, sliders, etc.

# How to use
```lua
local theme = alib.theme:new()

local window = alib.window:create(
   'window name',
   x, y, width, height,
   theme,
   outline thickness
)
```
## Example
```lua

local theme = alib.theme:new()

local window = alib.window:create(
   'main window', -- the window name
   300, 400, 500, 300, -- x, y, width, height
   theme, -- the theme
   2 -- the outline thickness (the window border)
)

```

## How to render (using example above)
You can render it once with ``:render()`` like this
```lua
window:render()
```
or inside a callback
```lua
callbacks.Register("Draw","something",function()
    window:render()
end)
```

## Properties
``name`` - is the name

``x`` is the X coordinate

``y`` is the Y coordinate

``width`` is the horizontal size

``height`` is the vertical size

``bg_color`` is the background color

``sel_color`` is the color when you hover the mouse in it

``outline_thickness`` is the thickness of the outline (border)

``outline_color``  is the color of the outline (border)

## Functions
```lua
window:render() -- renders the window but only it
window:getchildren() -- returns all buttons,checkboxes, etc; that has this window as a parent
window:destroy() -- makes the window be nil (i'm not sure if it works)
```