# Quest with template

Since you want to create a quest based on a created template, you just need to add a json file on quest resource location.

## Structure explained:

* **ID**: Unique string to identify your quest, it needs to be the same that json name without .json extension.

* **Title**: Whatever title you want to be displayed on quest log and quest tracked screens.
***

* **hasTimeLimit**: Boolean, determines if you want to have a timer on your quest

* **timeLimitInSeconds**: Integer of how long your time limit is. (In case of PROTECT_ENTITY quest, it's set to put the amount of time player needs to protect entity)

***

* **Goals**: List of goals of your quest
* **Type**: Type of your quest, you can take a look on `example - common - handler - questtype` to check what each handler does. Quest types:
>  - INTERACT_ENTITY
>  - KILL
>  - MOVE_TO
>  - COLLECT
>  - COLLECT_WITH_NBT
>  - XP

* **Target**: Minecraft tag determining what is the quest target. F.e: minecraft:iron_ingot
* **Amount**: Quantity of target to complete your quest.

***

* **Rewards**: A list of rewards player will earn when it completes the quest.
* **Type**: Type of the reward, there is only ITEM, but you can create your own handlers.
* **Tag**: Similar to Target of Goals, needs to be minecraft tag.
* **Amount**: Quantity of the reward player will earn

***

* **Requirements**: A list of requirements player need to get the quest. Do not confuse with Dialog Requirement.
* **Type**: Type of the requirement, there is only XP, but you can create your own handlers.
* **Requirements_min/max**: Player needs to be between both requirements to be able to get the quest.



***

ONLY FOR 1.4.0+
* description: Text field to add a description of the quest. It may be Lore, information about the quest, or whatever data you want to add.
* It allows [Formatting Codes](https://github.com/Zanckor/QuestAPI/wiki/Text-Formatting)


***
## Structure example: 
```{
  "id": "example_quest",
  "title": "quest_name.questapi.example_quest",
  "hasTimeLimit": false,
  "timeLimitInSeconds": 0,
  "goals": [
    {
      "type": "COLLECT",
      "target": "minecraft:iron_ingot",
      "amount": 1
    },
    {
      "type": "COLLECT_WITH_NBT",
      "target": "minecraft:iron_ingot",
      "amount": 1,
      "additionalClassData": {
        "display": "Iron"
      }
    },
    {
      "type": "MOVE_TO",
      "target": "0 / 0 / 0",
      "amount": 1,
      "additionalListData": [0, 0, 0]
    },
    {
      "type": "XP",
      "target": "",
      "amount": 1
    },
    {
      "type": "KILL",
      "target": "minecraft:pig",
      "amount": 1
    },
    {
      "type": "INTERACT_ENTITY",
      "target": "minecraft:pig",
      "amount": 1
    }
  ],
  "rewards": [
    {
      "type": "ITEM",
      "tag": "minecraft:coal",
      "amount": 64
    }
  ],
  "requirements": [
    {
      "type": "XP",
      "requirements_min": 0,
      "requirements_max": 10
    }
  ],
  "description": "Text example for §ndescription formatting§r. \\n \\nYou can add all formatting codes that Minecraft admits. As: \\n -§4Colors \\n -§lBold \\n -§mStrikethrough \\n -§nUnderline \\n -§oItalic \\n -Obfusc§kated",
}
```

# Resource Locations

## Quest (.json)
Quest files that will be used by the server as template to give quests have to go in `resources/data/<modid>/quest`.

# Registry json files
  * [Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates)
