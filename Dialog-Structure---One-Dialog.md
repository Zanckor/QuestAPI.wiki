# Structure example (One dialog)

```
{
  "dialog": [
    {
      "id": 0,
      "dialogText": "Hello adventurer, I need help with a task, would you help me?",
      "requirements": {
        "type": "QUEST",
        "quest_id": "questapi.collect_items",
        "requirement_status": "NOT_OBTAINED"
      },
      "options": [
        {
          "text": "Sure, tell me what you need.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.collect_items_dialog",
          "dialog": 1,
        },
        {
          "text": "No, sorry, I don\u0027t have time.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.collect_items_dialog",
          "dialog": 2,
        }
      ]
    }
  ],
  "description": "Text example for §ndescription formatting§r. \\n \\nYou can add all formatting codes that Minecraft admits. As: \\n -§4Colors \\n -§lBold \\n -§mStrikethrough \\n -§nUnderline \\n -§oItalic \\n -Obfusc§kated",
  "identifier": "questapi"
}
```