A 'button' is a button. You click it and something happens, there's not much to explain about it.

# How to use
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)

local button = alib.button.create(
    'button name',
    'text',
    x, y, width, height,
    theme,
    some_window,
    function()
        -- code goes here
    end
)
```

## Example
```lua
local theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)
local button = alib.button.create(
    'button',
    'text',
    10,50,100,40,
    theme,
    window,
    function(this)
        print("Hello, world!")
    end
)
```

## How to render (using example above)
You can render it once with ``alib.button.render()`` like this
```lua
alib.button.render(button)
```
or inside a callback
```lua
callbacks.Register("Draw","something",function()
    alib.button.render(button)
end)
```

## Properties
``name`` is the name of the button

``x`` is the X coordinate

``y`` is the Y coordinate

``width``  is the horizontal size

``height`` is the vertical size

``theme`` is the theme (colors, font, font size)

``text`` is the text displayed on the center of the button

``font`` the font used by the text

``parent`` the window that it belongs to (most of the time)

``text_color`` the color of the text

## Functions
```lua
button.click() -- clicks the button... i don't know what to explain about it
```