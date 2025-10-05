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
Controls how the lore is rendered.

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
