You can use console commands to make a ui or to test, idk what you'll use it for :skull: 

Currently alib has 2 commands:

```lua
alib create
alib help
```

You can use ```alib create``` for creating and changing an object

example:
`
alib create window {name = "main window", width = 800, height = 600, x = 10, y = 50}
`

You can use ```alib help``` to get info on how to use ```alib create``` for the object type

You can use ```alib help all``` to get all the object types it can use

example:

```
alib help button
```

output: name text x y width height 

Currently supports `window`, `button`, `slider`, `checkbox`, `combobox`, `round_button`