Similar to [NPC via EntityType](https://github.com/Zanckor/QuestAPI/wiki/NPC-via-EntityType), but this also allows more specific entity data via NBT.

This type of files store a list of dialogs that can be displayed when player interacts one of entity_types.

***

JSON structure explained:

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

Entity type is a list of EntityTypes that, when interacted by player, displays randomly one dialog from dialog_list, but also need to have one of list of condition.

Dialog list, same as dialog list from entity_type_list.

Conditions, is a list of conditions that need to be true to display the dialogs, each condition has nbt conditions, his own logic gate and list of dialogs.

NBT, also a list where you determine one or a few nbt conditions that need to match with entity data. Each nbt condition has tag, which is data name, for example, CustomName, and data value, in this case is the name of the entity gave via tag.

Logic gate, each condition has their own gate, it can be AND & OR. AND means that, if there is multiple nbt in given condition, all needs to be true. On other way, OR means that only 1 of nbt conditions needs to be true to display a dialog.


# Resource Locations

## CompoundTag (.json)
Files that will be used by the server as template to give quests have to go in `resources/data/<modid>/npc/compound_tag_list`.

***

*Note: If there is multiple conditions, all conditions will add their own dialog_list and after check all conditions, npc will randomly choose between them all.

*Note: If you also have compound_tag_lists, be careful using both at same time. I do not recommend have a compound_tag_list to EntityType villager and entity_type_list also with villager type. It may cause bugs.