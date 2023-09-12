## Custom Screens for QuestLog and QuestTracked in QuestAPI

This customization allows players to select the screen they prefer for QuestLog and QuestTracked features. Keep in mind that this customization is specific to your mod, and other mods can use their own identifiers, avoiding compatibility issues. Modpack makers can provide different screen options for their users to choose from.

If you want to use your custom screens for the QuestLog and QuestTracked features in QuestAPI, you have the option to do so. This customization can be done on a per-mod basis, ensuring compatibility with other mods.

### QuestTracked Screen

To create your own custom QuestTracked screen, follow these steps:

1. Create a custom class that extends `AbstractQuestTracked` for your QuestTracked screen.

2. Player selection of the desired screen is done through config files. It is recommended to use a configured mod where players can simply type the identifier of your custom class.

3. Register your custom QuestTracked screen with the following code:

```java
public static void registerScreen() {
    ScreenRegistry.registerQuestTrackedScreen(MOD_ID, new RenderQuestTracker());
}
```

Replace **MOD_ID** with your mod's identifier. You can register multiple screens if needed, each with a different identifier.


## QuestLog Screen


Creating a custom QuestLog screen is similar to QuestTracked. Follow these steps:

1. Create a custom class that extends AbstractQuestLog for your QuestLog screen.
2. Implement the modifyScreen method, which initializes your custom QuestLog screen.
3. Register your custom QuestLog screen with the following code:

```JAVA
public static void registerScreen() {
    ScreenRegistry.registerQuestLogScreen(MOD_ID, new QuestLog(Component.literal("quest_log_screen")));
}
```

Again, replace **MOD_ID** with your mod's identifier.

> **Note:** If you haven't registered your screen correctly, QuestAPI will display the default screen and may throw an exception. Ensure proper registration to use your custom screens seamlessly.