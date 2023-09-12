### EntityType JSON Structure

| Field               | Description                                                           | Example                                     |
| ------------------- | --------------------------------------------------------------------- | ------------------------------------------- |
| **ID**              | A unique identifier for the entity type.                               | `"id": "example_entity_type"`             |
| **Entity Type**     | A list of EntityTypes that trigger the display of dialogs when interacted with by players. | `"entity_type": ["minecraft:cat"]`       |
| **Dialog List**     | A list of dialogs that can be displayed when players interact with the specified entity types. Note that the dialog list entries must include the modid/datapack and id of the dialogs. | `"dialog_list": ["questapi.collect_items_dialog"]` |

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

### Resource Locations

EntityType JSON files are placed in `resources/data/<modid>/questapi/npc/entity_type_list` and serve as templates for the server to provide quests.

*Note: When using both compound_tag_lists and entity_type_list, exercise caution to avoid potential issues. It is not recommended to have a compound_tag_list for EntityType "villager" and also have entity_type_list entries with "minecraft:villager" as it may lead to bugs.*