In the case that you don't like how a screen is on base QuestAPI, there is a RegistryScreen that allows you to use your own Screen class on dialogs instead of mine.
You can use it per mod, so all your dialog screens will change, just adding your MOD_ID. Other way is writing a unique identifier that allows you to change the screen to determined dialogs.

*Note. This will only change to your specific mod, since another mod can use his own identifier, so If you are a ModPack maker this wont give you incompatibilities. Both mods will just have different screens.

To create your own DialogScreen , first of all you have to extend AbstractDialog to your custom class.
After that you will be forced to implement "modifyScreen" method, this is the class init.

Next of that, to add your custom class. you'll have to registry it:

```JAVA
    public static void registerScreen() {
        ScreenRegistry.registerDialogScreen(MOD_ID, new DialogScreen(Component.literal("dialog_screen")));
    }
```

You can change "MOD_ID" to your quest identifier if you want to have multiple screens, or your MOD_ID if you will only use one.


To use your screen to a specific dialog, you need to add your identifier, the first parameter of ScreenRegistry, on Dialog.json:

```JSON
{
  "dialog": [
    {
      "id": 0,
      "dialogTitle": "D. 1 - Inicio",
      "dialogText": "Hello adventurer, I need help with a task, would you help me?",
      "requirements": {
        "type": "QUEST",
        "global_id": "",
        "dialog_id": 0,
        "quest_id": "questapi_collect_items",
        "requirement_status": "NOT_OBTAINED"
      },
      "options": [
        {
          "text": "Sure, tell me what you need.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi_collect_items_dialog",
          "dialog": 1,
          "quest_id": ""
        },
        {
          "text": "No, sorry, I don\u0027t have time.",
          "type": "OPEN_DIALOG",
          "global_id": "questapi_collect_items_dialog",
          "dialog": 2,
          "quest_id": ""
        }
      ]
    }
  ],
  "identifier": "questapi"
}
```

*Note. If you dont add a identifier parameter to your .json it'll be automatically replaced with your modid.
*Note. If you didn't registered your screen correctly, QuestAPI will display default screen instead and throw an exception, so if you want to use default screen without exceptions just put "questapi" identifier.