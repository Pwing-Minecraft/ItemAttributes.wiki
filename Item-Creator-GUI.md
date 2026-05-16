**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This page covers the in-game Item Creator GUI for building and editing attributable items._

## Opening the Item Creator
To open the item creator, run /items creator.

## Main Flow
1. Click **Create or Modify Item**
2. Click an item in your inventory
3. If it is already attributable, the editor opens directly
4. If it is not attributable yet, you will first choose an item template
5. After template selection, the full editor opens

<img width="765" height="363" alt="image" src="https://github.com/user-attachments/assets/e2d8b374-893a-4d7b-9947-223445952e5b" />

## Last Edited Item
If you recently edited an item and closed the UI, a **Continue Editing Last Item** button appears in the creator menu.

This lets you quickly reopen the previous item without selecting it again.

<img width="719" height="366" alt="image" src="https://github.com/user-attachments/assets/33eac7ca-6209-4414-b412-f21552fe4976" />

## Editor Sections
The editor is centered around a live item preview and several edit buttons.

<img width="366" height="459" alt="image" src="https://github.com/user-attachments/assets/f3d95976-ed12-4be9-98fe-a57e2226b60c" />

### Attributes
Opens attribute selection.

Flow:
1. Click an attribute
2. Enter a value in chat
3. The attribute is applied and the item is re-rendered

### Slots
Opens slot management.

From this menu you can:
- Add an `attribute` slot
- Add an `attribute_list` slot
- Add a `spell` slot
- Delete a slot by entering its index in chat
- Toggle whether the item is a slot creator

### Tier
Opens tier selection and binds a tier from `tiers.yml`.

### Armor Set
Opens set selection, then set piece selection, and binds both to the item.

### Item Template
Opens template selection and binds a template from `item-templates.yml`.

### Display Name
Prompts for a custom display name in chat.

### Description
Prompts for a custom description in chat.

## Retrieving the Final Item
The center item preview can be clicked to retrieve the current edited item.

<img width="471" height="472" alt="image" src="https://github.com/user-attachments/assets/670e1b96-8580-4e92-a813-4da1738342de" />
