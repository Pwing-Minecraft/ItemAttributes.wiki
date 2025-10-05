_This picks up from the [Creating a New Item](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Creating-a-New-Item) tutorial, which covers how to create a new item with a template from ItemAttributes._

## What are Item Templates?
As briefly covered in the [Creating a New Item](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Creating-a-New-Item) tutorial, item templates control a number of factors relating to how an item is shown in-game, and how an item can be manipulated. Templates, in a nutshell, control *how* an item appears to users. This guarantees that items of the same template follow a consistent visual style.

## Item Template Options

### Name _(name)_
Controls how the name is rendered. 

### Flags _(flags)_
Item flags applied to the item which control which elements should be hidden. A list of item flags can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).

### Options _(options)_
General options for how an item with this template can be used.
| Option Key        | Description                                                                       | Default Value |
| ----------------- | --------------------------------------------------------------------------------  | ------------- |
| allow_renaming    | Whether items with this template can be renamed.                                  | false         |
| render_vanilla_attributes | Whether vanilla attributes will be rendered for items with this template. | false         |

### Lore _(lore)_
Controls how the lore is rendered. There are multiple lore renderers which control how various elements (i.e. attributes, armor sets, etc.) will render. Additionally, you can control whether certain renderers are applied based on whether the item has certain data included.

**simple**: Renders a list of predefined lines.
- `max-characters`: Sets how long each line can be before it wraps to the next line. Set to `-1` to disable.
- `header`: A line of text displayed above the configured lines.
- `footer`: A line of text displayed below the configured lines.
- `range`: A list of lines to render in the lore.

**attributes**: Renders all the attributes that are present on the item.
- `sort_order`: Controls how attributes are displayed. Allowed values: `alphabetical`, `highest_first`.
- `header`: A line of text displayed above the configured lines.
- `footer`: A line of text displayed below the configured lines.

**slots**; Renders all the slots that are present on the item.
- `display`: The format and styling to render each slot with.
- `displayed-slot-types`: The slot types that will be rendered with this renderer. Allowed values: `attribute`, `attribute_list`, `spell`.
- `header`: A line of text displayed above the configured lines.
- `footer`: A line of text displayed below the configured lines.

**spacer**: Add lines of blank text to the lore.
- `lines`: The number of lines to add.

**set** _(Pro)_: Renders armor set information of the item.
- `display`: The format and styling to render each set piece information with.
- `combine_bonuses`: Whether the set bonuses should be displayed as a single combined line.
- `bonus_header`: The header to apply over the bonus information.
- `header`: A line of text displayed above the configured lines. Only displays if `combine_bonuses` is set to `true`.
- `footer`: A line of text displayed below the configured lines.

A lore can have multiple lore renderers (as seen in the `equipment` example provided by the plugin), and these will render in the order they are specified. Creating a new lore renderer is as simple as adding a new entry to the list, with the lore render name (in lowercase) as the key. For example:
```yml
lore:
  - attributes: # <-- Key is specified here
      header: <yellow>Attributes:</yellow>
      footer: " "
  - slots: # <-- Key is specified here
      header: <yellow>Accessory Slots:</yellow>
      display: "<dark_gray>-</dark_gray> <gray>Slot:</gray> <white>%slot_info%</white>"
      footer: " "
      displayed-slot-types: [attribute, attribute_list]
```

## Lore Requirements
As seen in some of the built-in examples, it is possible to conditionally render certain lore lines. For instance, it would not make sense to render the item tier in the event none is specified.

See the [Item Requirements](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Item-Requirements) page for information on how item requirements work. 

## Item Template Variables
| Variable Name               | Description                                                                          | Format                |       
|---------------------------- |------------------------------------------------------------------------------------- | --------------------- |
| Name                        | The name of the item, as specified in the `/items name` command                      | %name%                | 
| Description                 | The description of the item, as specified in the `/items description` command.       | %description%         |
| Durability                  | The current durability of the item                                                   | %durability%          |
| Max Durability              | The maximum durability of the item                                                   | %max_durability%      |
| Slot Info                   | The current state of the rendered slot (only for `slots` lore type).                 | %slot_info%           |
| Tier                        | The tier of the item, as specified in the `/items tier` command.                     | %tier%                |
| Tier Color                  | The color of the tier the item has.                                                  | %tier_color%          |
| Tier Description            | The description of the tier the item has.                                            | %tier_description%    |
| Set Name _(Pro)_            | The name of the armor set the item belongs to (only for `sets` lore type).           | %set_name%            |
| Set Max Pieces _(Pro)_      | The maximum number of armor pieces the armor set has (only for `sets` lore type).    | %set_max_pieces%      |
| Set Equipped Pieces _(Pro)_ | The number of armor pieces from the set equipped (only for `sets` lore type).        | %set_equipped_pieces% |
| Piece Info _(Pro)_          | The name of the piece styled for whether it is equipped (only for `sets` lore type). | %piece_info%          |