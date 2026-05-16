**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This picks up from the [Setting Item Tiers](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Setting-Item-Tiers) tutorial which contains a general overview of the built-in tiers._

## Tier Options
These cover all the options which are configurable with tiers. Any of the built-in tiers can be modified, removed and new ones can easily be added.

### ID
The ID of the tier. This is the key used under the `tiers:` section in `tiers.yml`, and is also the value used when binding a tier to an item.

Example:
```yaml
tiers:
  ascended:
```

### Name _(name)_
The name of the tier.

### Description _(description)_
The description of the tier.

### Color _(color)_
The color of the tier. Can either be a named color (i.e. `gold`, `dark_purple`, etc.), or a hex code (i.e. `#d52b2b`).

## Example
```yaml
tiers:
  common:
    name: Common
    description: "Common items are the most basic and easy to find items."
    color: white
  ascended:
    name: Ascended
    description: "Ascended items have surpassed normal limits."
    color: light_purple
```

## Binding Tiers
A tier can be bound to the item in your hand with the following command:

```text
/items tier bind <tier_id>
```

## Tier Placeholders
There are placeholders which can be used in item templates:
- `%tier%` - The display name of the tier.
- `%tier_color%` - The color of the tier.
- `%tier_description%` - The description of the tier.

## Example Template Usage
```yaml
items:
  equipment:
    name: <%tier_color%>%name%</%tier_color%>
    lore:
      - simple:
          lines:
            - "<gray>Tier: <%tier_color%>%tier%<%tier_color%></gray>"
            - "<dark_gray>%tier_description%</dark_gray>"
```

## Reloading
After editing `tiers.yml`, reload the plugin for the changes to apply.

```text
/items reload
```