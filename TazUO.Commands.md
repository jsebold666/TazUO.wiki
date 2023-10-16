# Commands
CUO and TazUO have commands separate from the common server `[commands`, by using `-` as the deliminator.

## `-cast spellname`
You can type `-cast teleport` to attempt to cast that spell quickly, works with all standard spells (This will not work for servers with custom spells)

## `-skill skillname`
You can type `-skill remove t` to use the remove trap skill, this will match the first skill with that text in it's name, so if it uses the wrong skill try using the full skill name.


## `-marktile`
### `-marktile` With no arguments will mark the tile at your feet with hue 32

### `-marktile hue` Will mark the tile at your feet with the specified hue

### `-marktile x y hue` Will mark the tile at x, y with the specified hue on your current map

### `-marktile x y mapindex hue` Will mark the tile at x, y with the specified hue on the specified map(map #, not map name)

### How to remove a marked tile  
Use any of the above commands with -r added as the **first** argument(They still need a hue number to work, but it doesn't need to match)  
For example: `-marktile -r 988 1000 0` will remove the marked tile at 988, 1000 and your current map (hue number does not matter)  
`-marktile -r` will remove the marked tile at your current location