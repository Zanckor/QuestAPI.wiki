# For Modpack Makers

You Can Make a Quest Without Making Anything Else, But We Recommend Starting By Doing NPCs And Dialogues As This Is The Only Way To Give The Quests To Players Besides Commands.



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

* ID : Unique String To Identify Your Quest. It Must Be The Same As Your File Name. Note: ID must be in all lowercase letters with no spaces.

* Title : The Title That Will Be Displayed For Your Quest In The Quest Log And Quest Tracking Screens.

* hasTimeLimit : Boolean (Meaning It Only Accepts True Or False Values) , Determines If You Want To Have A Timer On Your Quest, Meaning That If The Player Didn't Complete The Quest Within This Time He Will Fail The Quest.

* timeLimitInSeconds: Integer (Number) Of How Long Your Time Limit Is. This Number Will Not Matter If hasTimeLimit Is False.

---
* Goals: List Of Goals Of Your Quest. The Goals Have No Order Meaning The Complete The Goals In Any Preferd Order.

* Type: Type Of Your Quest Goals , you can take a look on `example - common - handler - questtype` To Check What Each Handler Does. Goal types:

> * INTERACT_ENTITY : This Goal Is Completed By Interacting With The Given Entity For The Given Amount Of Times. Just A Right Click Is Counted As Interaction

> * KILL : This Goal Is Completed By Killing The Given Entinty For The Given Amount Of Times.

> * MOVE_TO : This Goal Is Completed By Visting The Given Coordinates .

> * COLLECT : This Goal Is Completed By Collecting The Given Amount Of The Given Item.

> * COLLECT_WITH_NBT : Is Like `COLLECT` But With NBT.

> * XP : This Goal Is Completed By Collecting The Given Amount Of XP

* Target : The Tag ( Name ) Of The Target. It Is Written In "MODID:ITEMNAME" , Example: For `Kill` "minecraft:creeper" For `COLLECT` "minecraft:iron_ingot"

You Can Leave This Empty For `XP` 

As For `"MOVE_TO"` The Target Is The Coordinates That Apear On The Quest Log And The Real Coordinates That You Should Go To Complete The Goal Are Determined By `"additionalListData"`

* Amount : The Amount Of The Given Task The Player Should Do To Complete The Goal. Example For `"KILL"` It Is The Number Of Times The Player Should Kill A Given Entity To Complete The Goal. NOTE: The Does Nothing To `"MOVE_TO"`.

---

* Rewards: A List Of Rewards The Player Will Earn When He Completes The Quest.

 Type: The Type Of The Reward. The Allowed Values Are:

> * COMMAND: Make The Given Command Run When The Player Completes The Quest.

> * ITEM: Give The Given Item To The Player When He Completes The Quest.

> * LOOT_TABLE: Gives All The Items In The Given Loot Table To The Player When He Completes The Quest.

> * QUEST: Makes The Given Quest Instantly Active When The Player Completes The Quest.

> * XP: Give The Given Amount Of Xp To The Player When He Completes The Quest.

* Tag: Similar To Target Of Goals, It Needs To Be Minecraft tag. In `"COMMAND"` This Will Be The Command That Will Run. In `"ITEM"` This Will Be The Item Given To The Player. In `"LOOT_TABLE"` This Will Be The Name Of The Loot Table. In `"QUEST"` This Will Be The Name Of The Quest To Start. You Can Leave This Empty When Using `"XP"` For Now.


* Amount: Quantity of the reward player will earn. This Is Counted In XP Points When Using `"XP"`. This Is The Nuber Of Rolls When Using `"LOOT_TABLE"`
This Does Nothing When Using `"QUEST"` Or `"COMMAND"`

---
* Requirements: A List Of Requirements A Player Needs To Get The quest. Do Not Confuse With Dialog Requirement.

* Type: Type Of Requirement, There Is Only XP, But You Can Create Your Own Handlers.

* Requirements_min/max: The Values The Player Needs To Be Between To Be Able To Get The Quest.

---

# ONLY FOR 1.4.0+

description: Text Field To Add A Description Of The Quest. It May Be Lore, Information About The Quest, Or Whatever Data You Want To Add.

It allows [Formatting Codes](https://github.com/Zanckor/QuestAPI/wiki/Text-Formatting)

---

# Resource Locations

Quest files that will be used by the server as template to give quests have to go in `resources/data/<modid>/quest`.

# Registry json files

[Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates)





