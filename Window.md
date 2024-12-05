A 'window' can be used to make it easier to position buttons, sliders, etc.

# How to use
```lua
local window = {
    x = integer, y = integer, width = integer, height = integer,
}
```

## How to render
```lua
callbacks.Register("Draw","something",function()
    alib.objects.window(window.width, window.height, window.x, window.y)
end)
```