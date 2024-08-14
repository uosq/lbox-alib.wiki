As you may have seen or not, every button, window, checkbox, dropdown and slider has 1 or more themes, it is used to define the color of the background, text and other stuff like fonts.

It's very simple how you can make a new theme


For v0.35+:
```lua
local my_awesome_theme = alib.theme("TF2 BUILD", 12, alib.rgb(65,65,65,255), alib.rgb(123,211,40,255), alib.rgb(255,255,255,255), alib.rgb(100,255,100,255), 2)
```

***

This applies only to 0.33 and below!! VVV

```lua
local my_awesome_theme = alib.theme:new()
```

You **COULD** if you want dont give it any arguments and it will create a 'default' theme

So let's spice it up a bit :)

```lua
local my_awesome_theme = alib.theme:new("TF2 BUILD", alib.rgba(40,40,40), alib.rgba(50,150,50), alib.rgba(255,255,255), alib.rgba(255,0,0))
```

Now we can use it on literally anything of the lib, cool right?

Some of the arguments are optional if the thing you want to give a theme to doesn't need it. For example a ``window`` doesn't need a ``text_color`` or ``sel_color`` so we can just make it a ``nil`` like this:
```lua
local my_awesome_theme = alib.theme:new("TF2 BUILD", alib.rgba(40,40,40), nil, nil, alib.rgba(255,0,0))
```

Hopefully this helped you a bit on making the themes :D