## Prerequisites 
- Must have Spigot 1.21.3+ in order to load the plugin. Versions below are NOT supported.
- Must have a basic understanding of YML as the majority of customizing this plugin involves it in some way.

## Installation 
This plugin needs no external dependencies or addons in order to run. Simply drop the plugin into your plugins folder and restart your server. Upon startup, all the necessary configuration files in order for ItemAttributes to work will be generated. These instructions are the same for both the Pro and Lite versions.

## Commands

**Attribute Commands**
- **/attributes bind <attribute> <value>** - Bind an attribute to an item.
- **/attributes iteminfo** - Get information about the attributes on an item.
- **/attributes list** - List all the attributes.
- **/attributes unbind <attribute>** - Unbind an attribute from an item.

**Item Commands**
- **/items name <name|clear>** - Set or clear the name of an item.
- **/items description <description|clear>** - Set or clear the description of an item.
- **/items template bind <template>** - Bind a template to an item.
- **/items tier bind <tier>** - Bind a tier to an item.
- **/items reload** - Reload the plugin.
- **/items slot add <slot>** - Add a slot to an item.
- **/items slot bind <slot> <value>** - Bind something to an existing slot.
- **/items slot remove <index>** - Remove a slot from an item.
- **/items slot creator** - Make an item a slot creator (toggle).
- **/items slot info** - See information about the occupied slots for your item.
- **/items creator** - Opens the item creator. _(Pro version only)_
- **/items database** - View the item database. _(Pro version only)_
- **/items generate <template> <generator>** - Generate an item. _(Pro version only)_
- **/items set bind <set> <piece>** - Bind a set to an item. _(Pro version only)_
- **/items set unbind** - Unbind a set from an item. _(Pro version only)_


## Permissions
**Attribute Command Permissions**
- **attributes.command.bind**
- **attributes.command.iteminfo**
- **attributes.command.list**
- **attributes.command.unbind**

**Item Command Permissions**
- **items.command.name**
- **items.command.description**
- **items.command.template.bind**
- **items.command.tier.bind**
- **items.command.reload**
- **items.command.slot.add**
- **items.command.slot.bind**
- **items.command.slot.remove**
- **items.command.slot.creator**
- **items.command.slot.info**
- **items.command.creator**
- **items.command.database**
- **items.command.generate**
- **items.command.set.bind**
- **items.command.set.unbind**