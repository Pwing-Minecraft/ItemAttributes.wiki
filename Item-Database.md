**This feature is part of the Pro version and requires a purchase of this plugin from SpigotMC.**

_This page covers the Item Database workflow and menu behavior._

## Overview
To open the database, run `/items database`.

<img width="357" height="454" alt="image" src="https://github.com/user-attachments/assets/54f5f2fa-c36f-4fd1-9d65-c543f49064cf" />

## Main Flow
When there are no category icons shown yet, you start on the standard database page. From this page, you can:

- Add items (**Add Item** button)
- Add a category (**Add Category** button)
- Set parent category (**Set Parent Category** button)

Once categories exist on the page:

- **Left-click category icon**: Open that category
- **Right-click category icon**: Delete that category (also removes all items in it)

<img width="546" height="356" alt="image" src="https://github.com/user-attachments/assets/a358fb5a-11e2-41cb-9b0c-0d2bc309e27d" />


The **Add Category** button remains available.


<img width="481" height="348" alt="image" src="https://github.com/user-attachments/assets/1e088de3-dc56-4b78-916a-11076471e185" />

## Adding Items
Items are added from the category page:

1. Click **Add Item**
2. Click an item in your inventory
3. The item is saved into the current category

<img width="688" height="471" alt="image" src="https://github.com/user-attachments/assets/6e4982d3-c7dd-4b2b-93da-d694acce7c2d" />

## Clicking Items
For item entries in a category:

- **Left-click item**: Adds that item to your inventory
- **Right-click item**: Deletes that item

<img width="385" height="506" alt="image" src="https://github.com/user-attachments/assets/dfafd0d4-978b-4b81-9f95-2b2421087a2d" />

## Setting Parent Category
Clicking **Set Parent Category** opens a list of other categories. This is how you build nested structures and sub-pages.

Example flow:

- `root`
- `category1` (parent = `root`)
- `category2` (parent = `category1`)

<img width="369" height="453" alt="image" src="https://github.com/user-attachments/assets/5d49f7a9-0f1d-4482-a85d-a94c9afc2b3b" />

<img width="577" height="347" alt="image" src="https://github.com/user-attachments/assets/7a1e4b4d-c8b3-4173-b648-0fd7aebc0e87" />

### Category Input Reference

#### Key
Internal ID for the category.

Rules:
- Lowercase letters, numbers, and underscores only (`^[a-z0-9_]*$`)

Example:
```text
weapons
```

#### Display Name
Shown in the GUI.

Example:
```text
Weapons
```

#### Item Type
Material used as the category icon.

Example:
```text
diamond_sword
```

## Notes
- Database file: `item-database.db`
- Root category (`root`) is always present

