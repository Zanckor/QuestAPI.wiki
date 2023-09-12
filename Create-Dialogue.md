# Creating Dialogs with JSON

To create a new dialog, simply add a JSON file to the dialog resource location. Below is an overview of the JSON structure, followed by examples for different `Requirements` and `Options`.

## Structure Overview

| Field          | Description                                        | Example                     |
|----------------|----------------------------------------------------|-----------------------------|
| **id**         | Unique identifier for this text.                  | `"id": 0`                   |
| **dialogText** | Text displayed to players on the DialogScreen.    | `"dialogText": "Hello..."`   |
| **Requirements** | Check player eligibility for this dialog.        | See examples below           |
| **Options**    | Player response options.                           | See examples below           |

### Requirements

You can create custom requirement types, but there are two default types: Dialog and Quest.

#### Quest Type

| Field                | Description                                            | Example                     |
|----------------------|--------------------------------------------------------|-----------------------------|
| **type**             | Requirement type (QUEST).                             | `"type": "QUEST"`           |
| **quest_id**         | Final quest ID including mod ID or datapack ID.       | `"quest_id": "questapi.collect_items"` |
| **requirement_status** | Player's progress with the quest (NOT_OBTAINED, IN_PROGRESS, COMPLETED). | `"requirement_status": "NOT_OBTAINED"` |

#### Dialog Type

| Field                | Description                                            | Example                     |
|----------------------|--------------------------------------------------------|-----------------------------|
| **type**             | Requirement type (DIALOG).                            | `"type": "DIALOG"`          |
| **dialog_id**        | Dialog ID to check if the player has read (e.g., 0). | `"dialog_id": 0`            |
| **requirement_status** | Player's interaction with the dialog (READ, NOT_READ). | `"requirement_status": "READ"` |

### Options

| Field          | Description                                        | Example                     |
|----------------|----------------------------------------------------|-----------------------------|
| **text**       | Player response text.                              | `"text": "Sure, tell me..."`|
| **Type**       | Option type (OPEN_DIALOG, CLOSE_DIALOG, ADD_QUEST). | `"type": "OPEN_DIALOG"`     |

## Requirement and Option Examples

### Quest Type Requirement

```json
{
  "type": "QUEST",
  "quest_id": "questapi.collect_items",
  "requirement_status": "NOT_OBTAINED"
}
```

### Dialog Type Requirement
```JSON
{
  "type": "DIALOG",
  "dialog_id": 0,
  "requirement_status": "READ"
}
```

### Option Example (OPEN_DIALOG)
```JSON
{
  "text": "Sure, tell me what you need.",
  "type": "OPEN_DIALOG",
  "global_id": "questapi.collect_items_dialog",
  "dialog": 1
}
```

### Option Example (CLOSE_DIALOG)
```JSON
{
  "text": "No problem.",
  "type": "CLOSE_DIALOG"
}
```

### Option Example (ADD_QUEST)
```JSON
{
  "text": "I'll start right now.",
  "type": "ADD_QUEST",
  "quest_id": "questapi.collect_items"
}
```


## Examples

- [Example of a Single Dialog](https://github.com/Zanckor/QuestAPI/wiki/Dialog-Structure---One-Dialog)
- [Example of a Full Conversation](https://github.com/Zanckor/QuestAPI/wiki/Structure-Example---Full-conversation)

### Resource Location

## Dialog (.json)

Dialog files that display text and options to the player are located in resources/data/<modid>/questapi/dialog.

## Registry JSON Files (Only for DEVS)

For more detailed information and examples, refer to the [Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates).