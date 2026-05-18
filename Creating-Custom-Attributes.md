**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This picks up from the [Attributes](https://github.com/Pwing-Minecraft/ItemAttributes/wiki/Attributes) tutorial which contains a general overview of the built-in attributes._

## Attribute Options
These cover all the options which are configurable with attributes. Any of the built-in attributes can be modified, removed and new ones can easily be added.

### ID
The ID of the attribute. This is the key used under the `attributes:` section in `attributes.yml`, and is also the value used when binding an attribute to an item.

Example:
```yaml
attributes:
  smite:
```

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
- `%operator%` - The rendered operator displayed based on the value of the attribute. If the number is positive, a `+` will be shown, and a `-` when negative.
- `%value%` - The displayed value of the attribute.

Example:
```yaml
display: "<yellow>%operator%%value% Smite</yellow>"
```

### Color _(color)_
The color of the attribute. Can either be a named color (i.e. `green`, `red`, etc.), or a hex code (i.e. `#d52b2b`).

### Slots _(slots)_
The slots which the attribute will work in. The following values can be used: `head`, `chest`, `legs`, `feet`, `main_hand`, `off_hand`, `body`, `all`.

Example:
```yaml
slots:
  - main_hand
  - off_hand
```

### Attribute Options _(attribute)_
Handles where, when and how the attribute is applied to the player. This contains many sub-options which control this behavior.

**Options:**
- `type`: The type of attribute. Either `vanilla` (which corresponds to the [built-in](https://minecraft.wiki/w/Attribute) vanilla keys), `external` for third party plugins, `builtin` which can store and apply values through events, or `redirect` which forwards a computed value to another destination.
- `key`: The key of the attribute. If using `vanilla` or `external`, this will correspond to the key of the vanilla attribute, or the external one. When using `builtin`, this is the key in which the attribute value is stored. For `redirect`, this is the key used by the redirect attribute itself.
- `operation`: Controls how the attribute value is applied. Either `add` which adds the raw value, `percentage` which turns the attribute into a percentage, or `total_percentage` which multiples based on the modifiers amounts. Modeled closely from the vanilla [operations](https://minecraft.wiki/w/Attribute#Operations) respectively.
- `modifier-expression`: Operations ran on the modifier value, allowing for more complex operations. Supports various math expressions (see defense attribute).
- `targeted-modifier-expression`: Optional named expressions for targeted event outputs.
- `event`: When the attribute should be applied. Typically useful for `builtin` attributes where the stored attribute value should be applied somewhere.
- `cancel-event`: Whether the event can be cancelled when the resulting value dictates cancellation.
- `source`: Redirect source config (used when `type: redirect`).
- `destination`: Redirect destination config (used when `type: redirect`).
- `destination-entity`: Redirect target entity, either `SELF` or `TARGET`.
- `success-event`: Optional event key to fire after a successful redirect application.

**Event List:**
- `entity_damage` - Called when a player deals damage. Lets you increase or decrease damage dealt.
- `entity_take_damage` - Called when an entity takes damage. Lets you increase or decrease the amount of damage an entity takes.
- `projectile_launch` - Called when a projectile launches. Lets you increase or decrease the amount of damage a projectile deals.
- `arrow_shoot` - Called when a player shoots a bow.
- `regen` - Called when a player heals. Lets you control how much a player heals or loses health.
- `projectile_damage` - Called when taking projectile damage.
- `suffocation_damage` - Called when taking suffocation damage.
- `fall_damage` - Called when taking fall damage.
- `fire_damage` - Called when taking fire or fire tick damage.
- `lava_damage` - Called when taking lava damage.
- `drowning_damage` - Called when taking drowning damage.
- `explosion_damage` - Called when taking explosion damage.
- `freeze_damage` - Called when taking freeze damage.
- `burn_damage` - Called when taking burn damage (hot floor/campfires).
- `starvation_damage` - Called when taking starvation damage.

## Example
```yaml
attributes:
  smite:
    name: Smite
    type: integer
    description: Adds smite to the player.
    display: "<yellow>%operator%%value% Smite</yellow>"
    color: yellow
    slots:
      - main_hand
      - off_hand
    attribute:
      type: builtin
      key: "itemattributes:smite"
      operation: add
      event: entity_damage
    requirements:
      - requires_entity:
          types:
            - bogged
            - drowned
            - husk
            - phantom
            - skeleton
            - skeleton_horse
            - stray
            - wither
            - wither_skeleton
            - zoglin
            - zombie
            - zombie_horse
            - zombie_villager
            - zombified_piglin
```

## Builtin Attribute Example
Builtin attributes can be used to store a value and apply it later through an event.

```yaml
attributes:
  regen:
    name: Regen
    type: integer
    description: Adds health regen to the player.
    display: "<light_purple>%operator%%value% Regen</light_purple>"
    color: light_purple
    slots:
      - body
    attribute:
      type: builtin
      key: "itemattributes:regen"
      operation: add
      modifier-expression: "%value%/3"
      event: regen
```

## Redirect Attribute Example
Redirect attributes can route an event-computed value from a source bridge into a different destination bridge.

```yaml
attributes:
  lifesteal:
    name: Lifesteal
    type: integer
    description: Heals based on damage dealt.
    display: "<light_purple>%operator%%value%% Lifesteal</light_purple>"
    color: light_purple
    slots:
      - main_hand
      - off_hand
    attribute:
      type: redirect
      key: "itemattributes:lifesteal"
      destination-entity: self
      source:
        type: builtin
        key: "itemattributes:damage"
        operation: add
        modifier-expression: "%value%/100 * %damage%"
        event: entity_damage
      destination:
        type: vanilla
        key: "minecraft:health"
        operation: add
```

## Binding Attributes
An attribute can be bound to the item in your hand with the following command:

```text
/attributes bind <attribute_id> <value>
```

Example:
```text
/attributes bind smite 15
```

## Reloading
After editing `attributes.yml`, reload the plugin for the changes to apply.

```text
/items reload
```

