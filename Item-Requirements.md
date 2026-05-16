**This feature is mostly part of the Pro version and requires a purchase of this plugin from SpigotMC.**

**In the free version, requirements are available for item template lore and template `creator-requirements` (socket/creator requirements).**

_This page explains requirement conditions used in attributes, item templates and lore rendering._

## What Are Requirements?
Requirements are conditional checks. If a requirement fails, that feature does not apply.

Requirements are used in multiple places:
- `attributes.yml` under an attribute's `requirements:`
- `item-templates.yml` under lore creator `requirements:`
- `item-templates.yml` under template `creator-requirements:` (slot creator socketing rules)

## Requirement Format
All requirements use the same list format:

```yaml
requirements:
  - requires_type:
      option: value
```

Example:

```yaml
requirements:
  - requires_component:
      key: "itemattributes:tier"
```

Multiple requirements are combined with **AND** logic (all listed requirements must pass).

## Where Requirements Can Be Used
Some requirements work everywhere, and some only work in specific situations:

- **Works everywhere**: `requires_attribute`, `requires_skill`
- **Item-only checks**: `requires_component`, `requires_item`
- **Entity/event-only checks**: `requires_entity`

In practice:

- **Lore `requirements`** and **template `creator-requirements`** support:
  - `requires_attribute`
  - `requires_skill`
  - `requires_component`
  - `requires_item`
- **Attribute `requirements`** can use all requirement types, including `requires_entity`

`requires_entity` is for combat/event conditions (for example, "only vs zombies") and does **not** work for lore display checks.

## Requirement Types

### Requires Attribute _(requires_attribute)_
Checks a player attribute value using a predicate.

This is primarily useful in player-based attribute calculations.

```yaml
requires_attribute:
  type: builtin
  key: "itemattributes:critical_chance"
  predicate: probability
  range: 0-100
```

#### Options
- `type`: `vanilla`, `external`, or `builtin`
- `key`: attribute key
- `predicate`: `probability`, `in_range`, `greater_than`, `less_than`, `equals`
- `range`: used by `probability` and `in_range` (example: `0-100`)
- `value`: used by `greater_than`, `less_than`, and `equals`

For predicate checks:
- Use `range` with `probability` and `in_range`
- Use `value` with `greater_than`, `less_than`, and `equals`

### Requires Skill _(requires_skill)_
Checks a player's skill level from supported skill plugins.

```yaml
requires_skill:
  key: "auraskills:mining"
  predicate: greater_than
  value: 10
```

#### Options
- `key`: namespaced skill key (namespace should match the skill plugin)
- `predicate`: `probability`, `in_range`, `greater_than`, `less_than`, `equals`
- `range`: used by `probability` and `in_range`
- `value`: used by `greater_than`, `less_than`, and `equals`

For predicate checks:
- Use `range` with `probability` and `in_range`
- Use `value` with `greater_than`, `less_than`, and `equals`

### Requires Component _(requires_component)_
Checks whether an item has a specific data component (optionally with a specific value).

This can be used with custom plugin data (like `itemattributes:tier`) and [vanilla components](https://minecraft.wiki/w/Data_component_format#List_of_components) (for example item data related to things like durability, custom name/lore data, etc.).

```yaml
requires_component:
  key: "minecraft:damage"
```

With value check:

```yaml
requires_component:
  key: "itemattributes:tier"
  value: "legendary"
```

#### Options
- `key`: component key
- `value` _(optional)_: required component value

### Requires Entity _(requires_entity)_
Checks entity type context (commonly for event-based attributes like damage events).

Most useful with event attributes such as `entity_damage`, `entity_take_damage`, and `projectile_launch`.

```yaml
requires_entity:
  types:
    - zombie
    - skeleton
    - wither_skeleton
```

#### Options
- `types`: list of allowed entity types

### Requires Item _(requires_item)_
Checks the item type against allowed material keys and/or [item tags](https://minecraft.wiki/w/Item_tag_(Java_Edition).

```yaml
requires_item:
  types:
    - "minecraft:diamond_sword" # Single item check
    - "#minecraft:swords" # All swords check
```

#### Options
- `types`: list of item keys or tags
  - Item key format: `namespace:item`
  - Tag format: `#namespace:tag_name`

## Common Use Cases

### 1) Conditional attribute by target entity
Example: apply `smite` only against undead-type entities.

```yaml
attributes:
  smite:
    # ...
    requirements:
      - requires_entity:
          types:
            - zombie
            - skeleton
            - wither_skeleton
```

### 2) Show lore only when an item has a component

```yaml
lore:
  - simple:
      requirements:
        - requires_component:
            key: "itemattributes:tier"
      lines:
        - "<gray>Tier: <%tier_color%>%tier%<%tier_color%></gray>"
```

### 3) Restrict slot creators to specific target item types
Use `creator-requirements` in an item template:

```yaml
items:
  gem:
    name: "%name%"
    creator-requirements:
      - requires_item:
          types:
            - "#minecraft:swords"
            - "#minecraft:axes"
```

