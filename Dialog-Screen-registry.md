### Custom Dialog Screens in QuestAPI
## Only for DEVS

If you wish to use your own custom dialog screens instead of the default ones provided by QuestAPI, you have the option to do so. This customization can be done on a per-mod basis, ensuring compatibility with other mods.

To create your custom DialogScreen, follow these steps:

1. Create a custom class that extends `AbstractDialog` for your dialog screen.
2. Implement the `modifyScreen` method within your custom class. This method initializes your custom screen.

Next, you need to register your custom screen for use within your mod:

```java
public static void registerScreen() {
    ScreenRegistry.registerDialogScreen(MOD_ID, new DialogScreen(Component.literal("dialog_screen")));
}
```

Replace **MOD_ID** with your mod's identifier. You can register multiple screens if needed, each with a different identifier.

To associate your custom screen with a specific dialog, make sure to include your identifier (the first parameter used in ScreenRegistry.registerDialogScreen) in your Dialog.json file like this:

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

If you forget to add an identifier parameter to your .json, it will be automatically replaced with your mod's identifier (modid). Keep in mind that if you haven't registered your screen correctly, QuestAPI will display the default screen and may throw an exception. To use the default screen without exceptions, simply put "questapi" as the identifier.
