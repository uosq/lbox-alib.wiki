The 'slider' is a slider, it has a value and can display text if you want.
# How to use
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local slider = alib.slider:create(
        name,
        x,
        y,
        width,
        height,
        theme,
        parent,
        min, max, value
)
```

## Example
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local slider = alib.slider.create("slider", 40, 80, 100, 20, theme, window, 0, 100, 0 )
```

## How to render (using the example above)
You can use .render(slider) to render it once like this
```lua
alib.slider.render(slider)
```
or use a callback to something like Draw
```lua
callbacks.Register("Draw","something", function()
    alib.slider:render(slider)
end)
```

## Properties
``name`` name of the slider

``x`` X coordinate
 
``y`` Y coordinate

``width`` horizontal size

``height`` vertical size

``theme`` the theme (colors, font, font size)

``parent`` the object above it

``min`` the lowest it can go (for example 0)

``max`` the highest it can go (for example 100)

``value`` the current value (for example 30)

## Functions
```lua
a.slider.render(slider) -- renders the slider
```