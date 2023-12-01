# Structure example (One dialog)

```
{
  "conversationID": "questapi.example_dialog", ##IMPORTANT, THIS IS ONLY FOR 4.1+
  "dialog": [
    {
      "id": 0,
      "dialogText": "Hello adventurer, I need help with a task, would you help me?",
      "requirements": {
        "type": "QUEST",
        "quest_id": "questapi.dialog_file_name",
        "requirement_status": "NOT_OBTAINED"
      },
      "options": [
        {
          "text": "Sure, tell me what you need.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.dialog_file_name",
          "dialog": 1
        },
        {
          "text": "No, sorry, I don\u0027t have time.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.dialog_file_name",
          "dialog": 2
        }
      ]
    }
  ],
  "identifier": "questapi"
}
```