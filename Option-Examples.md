## Add Quest
```
      "options": [
        {
          "text": "I\u0027ll start right now.",
          "type": "ADD_QUEST",
          "quest_id": "questapi.collect_items"
        }
      ]
```

## Close Dialog
```
      "options": [
        {
          "text": "Okay...",
          "type": "CLOSE_DIALOG",
          "global_id": "",
          "dialog": null,
          "quest_id": ""
        }
      ]
```

## Open Dialog
```
      "options": [
        {
          "text": "Sure, tell me what you need.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi.collect_items_dialog",
          "dialog": 1,
          "quest_id": ""
        }
       ]
```