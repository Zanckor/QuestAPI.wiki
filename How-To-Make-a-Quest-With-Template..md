# For Modpack Makers

If you don't want to use code you can still use datapacks. 


# A Structure Example For The Quest:

```JSON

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
# Structure explained:

* ID : Unique string to identify your quest. It must be the same as your file name. Note: ID must be in all lowercase letters with no spaces.

* Title : The title that will be displayed for your quest in the quest log and quest tracking screens.

* hasTimeLimit : boolean , Determines If You Want To Have A Timer On Your Quest, Meaning That If The Player Didn't Complete The Quest Within This Time He Will Fail The Quest. F.e: if you put false the quest wont have a time limit, if you put true the quest will be needed to be finished in the time limit, or will be failed

* timeLimitInSeconds: Integer of how long your time limit is. This number will not matter if hasTimeLimit is false.

---
* Goals: List of goals of your quest. the goals have no order meaning the complete the goals in any preferd order.

* Type: Type of your quest goals , you can take a look on `example - common - handler - questtype` to vheck what each handler does. Goal Types:

> * INTERACT_ENTITY : Completed by interacting with the given entity for the given amount of times. Just a Right Click is counted as interaction

> * KILL : Completed by killing the given entity for The Given Amount Of Times.

> * MOVE_TO : Completed By Visting The Given Coordinates. Note: It has a 10x10x10 failure coord, which means if you put 100, 100, 100, and the player is in 90,90,90, he will complete the goal.

> * COLLECT : Completed by collecting the given amount of the given item.

> * COLLECT_WITH_NBT : Is like `COLLECT` but with NBT.

> * XP : Completed by collecting the given amount of XP.

* Target : The tag of the target. It is written in "MODID:ITEMNAME" , Example: For `Kill` "minecraft:creeper" for `COLLECT` "minecraft:iron_ingot"

You can leave this empty for `XP` 

As for `"MOVE_TO"` the target ts the coordinates that Apear on the quest log and the real coordinates that you Should go to in order to complete the goal are determined by `"additionalListData"`

* Amount : The amount of the given task the player should do to complete the goal. Example: For `"KILL"` it is the number of times the player should kill a given entity to complete the goal. NOTE: This does nothing to `"MOVE_TO"`.

---

* Rewards: A list of rewards the player will earn when he completes the quest.

 Type: The type of the reward. The allowed values are:

> * COMMAND: Make the given command run when the player completes the quest.

> * ITEM: Give the given item to the player when he completes the quest.

> * LOOT_TABLE: Gives all the items in the given loot table to the player when he completes the quest.

> * QUEST: Makes the given quest instantly active when the player completes the quest.

> * XP: Give the given amount of Xp levels to the player when he completes the quest.

* Tag: Similar to target of Goals, it needs to be a Minecraft tag. In `"COMMAND"` this will be the command that will run. In `"ITEM"` this will be the item given to the player. In `"LOOT_TABLE"` this will be the name of the loot table. In `"QUEST"` this will be the name of the quest to start. You can leave this empty when using `"XP"` for now.


* Amount: Quantity of the reward the player will earn. This is counted in XP levels when using `"XP"`. This is the Number of rolls when using `"LOOT_TABLE"`
This does nothing when using `"QUEST"` Or `"COMMAND"`.

---
* Requirements: A list of requirements A player needs to get the quest. Do not confuse it with dialog requirements.

* Type: Type of requirement, there is only XP, but uou can create your own handlers.

* Requirements_min/max: The values the player needs to be between to be able to get the quest.

---

# ONLY FOR 1.4.0+

description: Text Field To Add A Description Of The Quest. It May Be Lore, Information About The Quest, Or Whatever Data You Want To Add.

It allows [Formatting Codes](https://github.com/Zanckor/QuestAPI/wiki/Text-Formatting)

---

# Resource Locations

Quest files that will be used by the server as templates to give quests have to go in `resources/data/<modid>/quest`.

# Registry json files

[Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates)





