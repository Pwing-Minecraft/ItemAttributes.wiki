**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

## Generator Basics

The item generator uses two sections in `item-generator.yml`:

- `generators:` - variable pools (random values)
- `items:` - item templates that consume those variables

At generation time, one value is selected from each generator list and injected into `%placeholder%` tokens in the item template.

## Generator Options

Each generator is a map of variables to lists of possible values.

```yaml
generators:
  boots:
    type: [Boots, Shoes, Sandals]
    descriptor: [Majestic, Cursed, Ancient]
    defense: [1, 2, 3]
```

### ID
The generator ID is the key under `generators:`.

### Variables
Each variable key becomes a placeholder usable as `%variable%` in `items:`.

Example:
```yaml
defense: [1, 2, 3]
```

This allows `%defense%` in item templates.

## Item Template Options

Items are defined under `items:` and are generated with a chosen generator.

```yaml
items:
  common_boots:
    type: leather_boots
    template: equipment
    name: "Common %type% of the %descriptor%"
    description: "These %type% were made from %material%."
    tier: common
    modifiers:
      - attribute:
          key: "itemattributes:defense"
          value: 1
          modifier-expression: "%defense%"
```

### ID
The internal item template ID under `items:`.

### Type _(type)_
The Minecraft item type (e.g. `leather_boots`, `diamond_sword`). Supports placeholders. Supports placeholders.

### Template _(template)_
The item template from `item-templates.yml` (e.g. `equipment`, `gem`).

### Name _(name)_
Generated item name. Supports placeholders.

### Description _(description)_
Generated item description. Supports placeholders and `<br>`.

### Tier _(tier)_
Tier ID from `tiers.yml`. Supports placeholders.

### Modifiers _(modifiers)_
Modifiers to apply to the generated item. Use the same format as set bonus modifiers.

## Placeholder Usage

You can use generator placeholders in:
- `type`
- `template`
- `name`
- `description`
- `tier`
- `modifier-expression`

Example:
```yaml
name: "Common %type% of the %descriptor%"
```

## Random Stats with `modifier-expression`

This is the most powerful part of generation. Use generator values directly in `modifier-expression`:

```yaml
generators:
  boots:
    defense: [1, 2, 3]

items:
  common_boots:
    modifiers:
      - attribute:
          key: "itemattributes:defense"
          value: 1
          modifier-expression: "%defense%"
```

Each generated item will get random defense (`1`, `2`, or `3`).

You can also do math:

```yaml
modifier-expression: "%defense% * 2"
```

> `value` is still required in config, but `modifier-expression` controls the final calculated value when provided.

## Full Example

```yaml
generators:
  boots:
    type: [Boots, Shoes, Sandals, Greaves, Slippers, Footgear]
    descriptor: [Hidden, Majestic, Undead, Underground, Enchanted, Cursed, Blessed, Ancient, Worn]
    defense: [1, 2, 3]
    origin: [ancient ruins, shadow realm, forgotten temple, cursed battlefield, sky kingdom]
    material: [dragonhide, woven silk, obsidian leather, spectral thread, ironbark]
    wearer: [a fallen hero, a forgotten king, a wandering monk, a vengeful spirit, a lost child]
    enchantment: [swift steps, silent movement, fire walking, frost resistance, spectral grip]
    condition: [well-preserved, barely intact, scorched, moss-covered, blood-stained]
    crafted: [forged by hand, stitched with care, hammered in haste, enchanted under moonlight, cobbled together, woven in secrecy]
    worn: [in countless battles, during sacred rituals, on a long pilgrimage, through cursed lands, while fleeing a siege, beneath royal robes]

items:
  common_boots:
    type: leather_boots
    template: equipment
    name: "Common %type% of the %descriptor%"
    description: "<dark_gray>Equipment</dark_gray><br><br>These %condition% %type% were %crafted% from %material% in the %origin%. Once worn %worn% by %wearer%, they now carry the power of %enchantment%."
    tier: common
    modifiers:
      - attribute:
          key: "itemattributes:defense"
          value: 1
          modifier-expression: "%defense%"
```

## Generating Items

Generate an item with:

```text
/items generate <item_id> <generator_id>
```

Example:

```text
/items generate common_boots boots
```

`item_id` is from `items:` and `generator_id` is from `generators:`.

## Reloading

After editing `item-generator.yml`, reload the plugin:

```text
/items reload
```


