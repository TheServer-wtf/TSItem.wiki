# How to work with this plugin

For a list of functions [Click here](https://github.com/TheServer-wtf/TSItem/wiki/Functions)!

For a list of Materials [Click here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)

```yaml
onjoin:
  # This will force the item to the specified slot, any item in that slot will be replaced
  - 'forcehotbar$menu:3'
  # Place the item in the first available slot. If no slot is available, this will fail silently.
  - 'hotbar$cmd'
# if set to true, the plugin will ignore the onjoin section
disableonjoin: false
# List of items
items:
  # The key can be anything, but must be in valid YAML format
  menu:
    # Display name of the item
    name: 'Item name'
    # Material of the item
    material: BOW
    # The lore
    lore:
      - '&cLore of'
      - '&fthe item'
    # Amount of item
    amount: 1
    # If this is set, when the player has the permission below, the item will be given to them
    execute: menu
    # If this is set, only players with this permission will get the item
    permission: ''
    # If you have a resource pack and you use a custom model, provide the CustomModelData NBT tag here
    custommodeldata: 123
    # The function of the item
    function: menu
    # The menu to open when clicked
    menu: first
  cmd:
    name: '&cCommand test'
    material: COMMAND_BLOCK
    amount: 1
    permission: ''
    # This limits how many seconds the player have to wait before using the item again
    limit: 1
    function: command
    # List of commands to run. To run the command as console, prefix the command with 'CONSOLE$' (This is case-sensitive!!!)
    commands:
      - 'me Executed command...'
      - 'CONSOLE$me %player% is an idiot :P'
```