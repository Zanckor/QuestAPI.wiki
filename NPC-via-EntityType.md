If you want to create an entity that gives quests to players, you can use dialogs and entity_type_list.
It is a json that declares what type of entity types display players dialogs.

This type of files store a list of dialogs that can be displayed when player interacts one of entity_types.

***

JSON structure explained:

```JSON
{
  "id": "example_entity_type",
  "entity_type": [
    "minecraft:cat"
  ],
  "dialog_list": [
    "questapi.collect_items_dialog"
  ]
}
```

Entity type is a list of EntityTypes that, when interacted by player, displays randomly one dialog from dialog_list.

Dialog list, also a list, but determines what dialogs can be displayed. Note that it needs to be final string, not just id, it needs to be modid/datapack + id

id needs to be exactly the same as file_name

# Resource Locations

## EntityType (.json)
Files that will be used by the server as template to give quests have to go in `resources/data/<modid>/npc/entity_type_list`.

*Note: If you also have compound_tag_lists, be careful using both at same time. I do not recommend have a compound_tag_list to EntityType villager and entity_type_list also with villager type. It may cause bugs.