A 'checkbox' is usually used to store either a ``true`` or a ``false``
# How to use
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local checkbox = alib.checkbox.create(
name, x, y, size, theme, parent, click
    name,
    x,
    y,
    size,
    theme,
    parent,
    function that gets called when clicked
)
```
## Example
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local checkbox = alib.checkbox:create(
    'checkboxlol',"lol",
    10,250,20,1,
    window,
    theme,
    function(this)
        print(this.checked)
    end
)
```
## How to render (using the example above)
You can use alib.checkbox.render(checkbox) to render it once like this
```lua
alib.checkbox.render(checkbox)
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    alib.checkbox.render(checkbox)
end)
```
## Properties
``name`` name of the checkbox

``x`` X coordinate
 
``y`` Y coordinate

``width`` horizontal size

``height`` vertical size

``checked`` if its true or false

``parent`` the window above it