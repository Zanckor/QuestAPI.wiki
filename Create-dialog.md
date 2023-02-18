As quest json, to create a new dialog, you just need to add a json file on dialog resource location.

# Structure explained

* Dialog: It is a List of dialogues that will be displayed.

* ID: Internal ID of a single text inside the dialogues. On dialogue display, the first dialogue displayed is last one (If player fits requirements, else it will go to next one) This structure is similar of how CustomNPC mod works, so will be displayed the last available dialogue.

* DialogTitle: This is a help to develepor, so you can recognize easily what dialogue are you editing.

* DialogText: String that will be displayed to player.

* Requirements:
  * Type: QUEST or DIALOG, you can selected what type of requirements you wantto check of player.

  * Global_ID: String of dialogue that you want to check (Add content if you selected DIALOG, else put "")

  * DIALOG_ID: Integer of what dialog text you want to check (Add content if you selected DIALOG, else put null)

  * Quest_ID: String of the quest (without .json) you want to check (Add content if you selected QUEST, else put "")

  * Requirement_Status:

  * QUEST TYPE:
    * NOT_OBTANIED
    * IN_PROGRESS
    * COMPLETED (This also fit on failed quest)

  * DIALOG TYPE:
    * READ
    * NOT_READ

* Options: Player answer to npc text

  * Text: Displayed answer of player

  * Type: Whatever you want to happen on player click this option:

    * OPEN_DIALOG
    * CLOSE_DIALOG
    * ADD_QUEST
    * REMOVE_QUEST

  * Global_ID | Dialog | Quest_ID: Same that requirements parameters.

* IDENTIFIER: Unique identifier to use a specific dialog screen.


***

## Structure Examples

[Structure example - One dialog](https://github.com/Zanckor/QuestAPI/wiki/Dialog-Structure---One-Dialog)

[Structure example - Full conversation](https://github.com/Zanckor/QuestAPI/wiki/Structure-Example---Full-conversation)

# Resource Locations

## Dialog (.json)
Quest files that will be used by the server as template to give quests have to go in `resources/data/<modid>/dialog`.
