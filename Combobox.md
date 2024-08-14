A 'combobox' is basically a ``table`` that you can click
# How to use
```lua
local combobox = alib.combobox:create(
       name,
       parent,
       x, y,
       width, height,
       theme,
       items
)
```
## Example
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local combobox = alib.combobox.create(
    'ddrop',
    window,
    40, 250, 100, 20,
    theme,
    {"hi mom","hi dad"}
)
```

## How to render (using the example above)
You can use alib.combobox.render(combobox) to render it once like this
```lua
alib.combobox.render(combobox)
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    alib.combobox.render(combobox)
end)
```
## Properties
``name`` the name of it

``x`` the X coordinate

``y`` the Y coordinate

``height`` the vertical size

``width`` the horizontal size

``theme``is the theme (colors, font, size)