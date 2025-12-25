**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This picks up from the [Attributes](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Attributes) tutorial which contains a general overview of the built-in attributes._

## Attribute Options
These cover all the options which are configurable with attributes. Any of the built-in attributes can be modified, removed and new ones can easily be added.

### Name _(name)_
The name of the attribute.

### Description _(description)_
The description of the attribute.

### Type _(type)_
The type of attribute. There are two options:
- `integer` - The attribute value is stored as a whole number (i.e. `1`).
- `double` - The attribute is stored as a decimal (i.e. `1.0`).

### Display _(display)_
The lore line which is rendered in the item. There are placeholders which can be used here:
- `%operator% - The rendered operator displayed based on the value of the attribute. If the number is positive, a `+` will be shown, and a `-` when negative.
- %value% - The displayed value of the attribute.

### Color _(color)_
The color of the attribute. Can either be a named color (i.e. green, red, etc.), or a hex code (i.e. `#d52b2b`)

### Slots _(slots)_
The slots which the attribute will work in. The following values can be used: `head`, `chest`, `legs`, `feet`, `main_hand`, `off_hand)`, `body`, `all`.

### Attribute Options _(attribute)_