Similar to [NPC via EntityType](https://github.com/Zanckor/QuestAPI/wiki/NPC-via-EntityType), but this also allows more specific entity data via NBT.

### CompoundTag JSON Structure

| Field               | Description                                                           | Example                                   |
| ------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| **ID**              | A unique identifier for the dialog compound tag json.                              | `"id": "example_compound_tag"`           |
| **Entity Type**     | A list of EntityTypes that trigger the display of dialogs when interacted with by players. | `"entity_type": ["minecraft:villager"]` |
| **Conditions**      | A list of conditions that must be met for dialogs to be displayed.     | See example below                         |

### Conditions

Conditions are objects that include the following fields:

| Field               | Description                                                           | Example                                      |
| ------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| **NBT**             | A list of NBT (Named Binary Tag) conditions that must match entity data. Each NBT condition includes a tag and a value. | See example below                        |
| **Logic Gate**      | Specifies the logic gate to use for this condition. It can be "AND" (all NBT conditions must be true) or "OR" (at least one NBT condition must be true). | `"logic_gate": "OR"`                  |
| **Dialog List**     | A list of dialogs to be displayed if this condition is met.           | `"dialog_list": ["questapi.collect_items_dialog"]` |

### NBT Conditions

NBT conditions are objects that include the following fields:

| Field               | Description                                                           | Example                                      |
| ------------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| **Tag**             | The data name (tag) to check in the entity's NBT data.                | `"tag": "VillagerData"`                     |
| **Value**           | The expected value that must match the entity's NBT data for this condition to be true. | `"value": "minecraft:librarian"` |

### Resource Locations

CompoundTag JSON files are placed in `resources/data/<modid>/questapi/npc/compound_tag_list` and serve as templates for server use.


> **Pro Tip:** If there is multiple conditions, all conditions will add their own dialog_list and after check all conditions, npc will randomly choose between them all.

> **Note:** If you also have compound_tag_lists, be careful using both at same time. I do not recommend have a compound_tag_list to EntityType villager and entity_type_list also with villager type. It may cause bugs.

***

```JSON
{
  "id": "example_compound_tag",
  "entity_type": [
    "minecraft:villager"
  ],
  "conditions": [
    {
      "nbt": [
        {
          "tag": "VillagerData",
          "value": "minecraft:librarian"
        },
        {
          "tag": "CustomName",
          "value": "Jeb"
        }
      ],
      "logic_gate": "OR",
      "dialog_list": [
        "questapi.collect_items_dialog"
      ]
    },
    {
      "nbt": [
        {
          "tag": "CustomName",
          "value": "Jorge"
        }
      ],
      "logic_gate": "OR",
      "dialog_list": [
        "questapi.collect_items_dialog"
      ]
    }
  ]
}
```
