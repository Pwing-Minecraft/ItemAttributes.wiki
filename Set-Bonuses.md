**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This picks up from the [Modifying Item Templates](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Modifying-Item-Templates) tutorial which contains a general overview of the built-in attributes._

## Set Options
Set bonuses allow groups of items to be linked together into a named set. When a player equips a certain number of pieces from the same set, bonuses are automatically applied to them. Bonuses can be tiered, requiring 2 pieces for one effect and 4 pieces for another.

### ID
The internal ID of the set. This is the key used under the `sets:` section.

Example:
```yaml
sets:
  duke:
```

### Name _(name)_
The display name of the set. Supports MiniMessage formatting.

Example:
```yaml
name: <gradient:aqua:dark_aqua:aqua>Duke Set</gradient>
```

### Slots _(slots)_
The equipment slots checked counting how many pieces of the set a player is wearing. The following values can be used: `head`, `chest`, `legs`, `feet`, `main_hand`, `off_hand`, `body`, `all`.

Example:
```yaml
slots:
  - body
```

> Using `body` covers all standard armor slots (head, chest, legs, feet).

### Pieces _(pieces)_
The items that belong to the set. Each entry under `pieces:` defines an individual armor piece by its ID.

```yaml
pieces:
  piece_id:
    name: Piece Display Name
    unequipped-color: gray
    equipped-color: white
```

#### Piece Options

##### ID
The internal ID of the piece. Used when binding the piece to an item.

##### Name _(name)_
The display name of the piece shown in item lore.

##### Unequipped Color _(unequipped-color)_
The color of the piece name in lore when the player does **not** have it equipped.

##### Equipped Color _(equipped-color)_
The color of the piece name in lore when the player **does** have it equipped.

### Bonuses _(bonuses)_
A list of bonuses applied when the player is wearing enough pieces. Multiple bonuses can be defined at different piece thresholds.

```yaml
bonuses:
  - required-item-count: 2
    descriptor: <dark_gray>2 Set Effect</dark_gray>
    modifiers:
      - attribute:
          key: "itemattributes:health"
          value: 2
  - required-item-count: 4
    descriptor: <dark_gray>4 Set Effect</dark_gray>
    modifiers:
      - attribute:
          key: "itemattributes:damage"
          value: 2
```

#### Bonus Options

##### Required Item Count _(required-item-count)_
The number of set pieces the player must have equipped for this bonus to be applied.

##### Descriptor _(descriptor)_
The label shown in item lore next to this bonus. Supports MiniMessage formatting.

##### Modifiers _(modifiers)_
The list of modifiers applied when the bonus is active. Currently supports `attribute` modifiers.

**`attribute` modifier options:**
- `key`: The namespaced key of the attribute to apply (e.g. `itemattributes:health`).
- `value`: The numeric value to add.
- `modifier-expression` _(optional)_: A math expression applied to the value before it is added. Supports the same expressions as attributes.

Example:
```yaml
modifiers:
  - attribute:
      key: "itemattributes:health"
      value: 5
```

## Full Example

```yaml
sets:
  duke:
    name: <gradient:aqua:dark_aqua:aqua>Duke Set</gradient>
    slots:
      - body
    pieces:
      duke_helmet:
        name: Duke Helmet
        unequipped-color: gray
        equipped-color: white
      duke_chestplate:
        name: Duke Chestplate
        unequipped-color: gray
        equipped-color: white
      duke_leggings:
        name: Duke Leggings
        unequipped-color: gray
        equipped-color: white
      duke_boots:
        name: Duke Boots
        unequipped-color: gray
        equipped-color: white
    bonuses:
      - required-item-count: 2
        descriptor: <dark_gray>2 Set Effect</dark_gray>
        modifiers:
          - attribute:
              key: "itemattributes:health"
              value: 2
      - required-item-count: 4
        descriptor: <dark_gray>4 Set Effect</dark_gray>
        modifiers:
          - attribute:
              key: "itemattributes:damage"
              value: 2
```

<img width="367" height="401" alt="image" src="https://github.com/user-attachments/assets/15fd143a-8fb6-496e-9ac4-47631fdcde16" />

## Binding a Set Piece to an Item

After creating your set, reload the plugin and bind a piece to the item in your hand:

```text
/items set bind <set_id> <piece_id>
```

Example:
```text
/items set bind duke duke_helmet
```

To remove the set binding from an item:

```text
/items set unbind
```

## Rendering Sets in Item Templates

The set lore section in item templates controls how the set is displayed on an item. The default `equipment` template includes a set section:

```yaml
- spacer:
    requirements:
      - requires_component:
          key: "itemattributes:set"
- set:
    header: "%set_name% <dark_gray>(%set_equipped_pieces%/%set_max_pieces%)</dark_gray>"
    display: "<dark_gray>-</dark_gray> <white>%piece_info%</white>"
    combine-bonuses: true
    bonus-header: "<yellow>Bonuses:</yellow>"
```

### Set Lore Options

- `header` — The line displayed above the piece list.
- `display` — The format for each piece in the set.
- `footer` — An optional line displayed after the piece list.
- `combine-bonuses` — When `true`, all bonuses are combined into a single list with their descriptors inline. When `false`, each bonus is shown in its own block.
- `bonus-header` — The header line shown above the bonus list (only used when `combine-bonuses` is `true`).

### Set Placeholders

- `%set_name%` — The display name of the set.
- `%set_max_pieces%` — The total number of pieces in the set.
- `%set_equipped_pieces%` — The number of pieces the viewing player currently has equipped.
- `%piece_info%` — The name of the piece, colored based on whether it is equipped or not.

## Reloading

After editing `sets.yml`, reload the plugin for the changes to apply.

```text
/items reload
```

