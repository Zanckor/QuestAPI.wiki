# Structure example (One dialog)

```
{
  "dialog": [
    {
      "id": 0,
      "dialogTitle": "D. 1 - Inicio",
      "dialogText": "Hello adventurer, I need help with a task, would you help me?",
      "requirements": {
        "type": "QUEST",
        "global_id": "",
        "dialog_id": null,
        "quest_id": "questapi.collect_items",
        "requirement_status": "NOT_OBTAINED"
      },
      "options": [
        {
          "text": "Sure, tell me what you need.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.collect_items_dialog",
          "dialog": 1,
          "quest_id": ""
        },
        {
          "text": "No, sorry, I don\u0027t have time.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.collect_items_dialog",
          "dialog": 2,
          "quest_id": ""
        }
      ]
    }
  ],
  "identifier": "questapi"
}
```