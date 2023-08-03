As quest json, to create a new dialog, you just need to add a json file on dialog resource location.

# Structure explained

* id - That's an identifier of this concrete text, that can be used for check if player has read an option or not.
* dialogText - Whatever text is displayed to player on DialogScreen.

***

### Requirements
Type - You can create your own types, but by default there are: Dialog & Quest.
*Each type has a different structure:

QUEST Type:
* quest_id - Whatever final quest id you wanna check, added modid or datapack id. F.e. questapi.collect_items
* requirement_status: "NOT_OBTAINED, IN_PROGRESS, COMPLETED":
1.       "NOT_OBTAINED": Player had never got that quest, if he completed or failed it means that he has obtained it before
1.       "IN_PROGRESS": Player actually has quest active
1.       "COMPLETED": "Player completed successfully the quest, failed do not count


DIALOG Type:
* dialog_id - id of actual dialog. F.e. If you wanna check if player has read first text of current dialog, put number 0
* requirement_status - "READ, NOT_READ":
1.       "READ": Player had read this text before
1.       "NOT_READ": Player had never read that dialog

***

### Options
* text - String displayed to player has response text

Type - You can create your own types, but by default there are: OPEN_DIALOG, CLOSE_DIALOG, ADD_QUEST.
*Each type has a different structure:

OPEN_DIALOG Type:
* global_id - Final id of your dialog file. F.e. questapi.collect_items_dialog
* dialog - Number of dialog id. F.e. For first dialog number should be 0

CLOSE_DIALOG Type:
* Non field is needed

ADD_QUEST Type:
* quest_id - Final id of your quest file. F.e. questapi.collect_items


* IDENTIFIER: Unique identifier to use a specific dialog screen.

***

* description: Text field to add a description of the quest. It may be Lore, information about the quest, or whatever data you want to add.
* It allows [Formatting Codes](https://github.com/Zanckor/QuestAPI/wiki/Text-Formatting)

***

## Structure Examples

[Structure example - One dialog](https://github.com/Zanckor/QuestAPI/wiki/Dialog-Structure---One-Dialog)

[Structure example - Full conversation](https://github.com/Zanckor/QuestAPI/wiki/Structure-Example---Full-conversation)

***

## Examples for each Requirement and Option

[Requirement Examples](https://github.com/Zanckor/QuestAPI/wiki/Requirement-Examples)

[Requirement Examples](https://github.com/Zanckor/QuestAPI/wiki/Option-Examples)

***

# Resource Locations

## Dialog (.json)
Dialog files that will display player the text and options are located in `resources/data/<modid>/dialog`.

# Registry json files
  * [Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates)
