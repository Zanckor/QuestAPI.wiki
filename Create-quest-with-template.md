# Creating a Quest with a Template

When creating a quest using a predefined template, you'll work with a JSON file located in the quest resource location. Below, we explain the key components of this JSON template and provide examples for each.

## Template Structure

| Field                  | Description                                            | Example                    |
|------------------------|--------------------------------------------------------|----------------------------|
| **ID**                 | Unique string to identify your quest. Can't have uppercase or spaces. **Needs to be exactly the same that the file name**                | `"id": "example_quest"`    |
| **Title**              | The title displayed on the quest log and screens.    | `"title": "Example Quest"` |
| **Time Limit**         | Determine if the quest has a time limit.             | `"hasTimeLimit": false`     |
|                        | Time limit in seconds (0 for no limit).              | `"timeLimitInSeconds": 0`  |
| **Goals**              | A list of quest goals.                                | [Goal Examples](https://github.com/Zanckor/QuestAPI/wiki/Goal-Examples)          |
| **Rewards**            | A list of rewards for quest completion.              | [Reward Examples](https://github.com/Zanckor/QuestAPI/wiki/Reward-Examples)          |
| **Requirements**       | Player requirements to accept the quest.             | See example below (Replace with "NONE" if quest don't need requirements)          |
| **Description** (1.3.9+) | Additional quest description with formatting.         | See example below          |

### Goals

For each goal, specify:
- **Type**: Quest type (e.g., COLLECT, KILL, MOVE_TO).
- **Target**: The Minecraft tag for the quest target.
- **Amount**: The required quantity to complete the quest.

### Rewards

Define rewards with:
- **Type**: Reward type (typically ITEM).
- **Tag**: The Minecraft tag for the reward.
- **Amount**: The quantity of the reward.

### Requirements

Specify player requirements with:
- **Type**: Requirement type (usually XP).
- **Min/Max**: Player requirements for eligibility.

### Description (1.3.9+)

Add a quest description, lore, or additional information. You can use Minecraft formatting codes.

## Example Structure

```json
{
  "id": "example_quest",
  "title": "Example Quest",
  "hasTimeLimit": false,
  "timeLimitInSeconds": 0,
  "goals": [
    {
      "type": "COLLECT",
      "target": "minecraft:iron_ingot",
      "amount": 100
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
  "description": "Complete this quest to earn rewards!"
}
```

## Resource Location

Quest (.json) files are placed in resources/data/<modid>/questapi/quest to serve as templates for server use.

## Registry JSON Files (Only for DEVS)

For more detailed information and examples, refer to the [Registry template files](https://github.com/Zanckor/QuestAPI/wiki/Register-File-Templates).