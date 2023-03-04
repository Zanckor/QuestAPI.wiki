If you wan't to use your own class on QuestLog/QuestTracked screens, there is a RegistryScreen that allows you to use your own Screen class instead of mine.

Player needs to select what screen they want with config files (Recommend to use Configured mod) just typing the identifier of your class.

*Note. This will only change to your specific mod, since another mod can use his own identifier, so If you are a ModPack maker this wont give you incompatibilities. User will just select between different screens.


## QuestTracked screen
To create your own Screen, first of all you have to extend AbstractQuestTracked to your custom class.

## QuestLog screen
Similar to QuestTracked, but you need to extend AbstractQuestLog.
After that you will be forced to implement "modifyScreen" method, this is the class init.


Now, to add your custom class. you'll have to registry it:

```JAVA
    public static void registerScreen() {
            ScreenRegistry.registerQuestTrackedScreen(MOD_ID, new RenderQuestTracker());
            ScreenRegistry.registerQuestLogScreen(MOD_ID, new QuestLog(Component.literal("quest_log_screen")));
    }
```


You can change "MOD_ID" to your custom identifier if you want to have multiple screens, or your MOD_ID if you will only use one.
*Note. If you didn't registered your screen correctly, QuestAPI will display default screen instead and throw an exception.