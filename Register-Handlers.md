When you have finished creating your Handlers correctly, to use them you need to register the Enums and Classes.
Since all regsitry is done inside the ENUMs you just need to call them.

Inside your MAIN constructor. you need to call the registries:

```JAVA
public MainConstructor(){
        QuestTemplateRegistry.registerX(YourEnumClass.ENUM);
}
```

You need to replace YourEnumClass with your class and your ENUM, and registerX depending what are you trying to register:

* GoalType - registerQuest
* TargetType - registerTargetType
* QuestReward - registerReward
* QuestRequirement - registerQuestRequirement
* DialogRequirement - registerDialogRequirement
* DialogOption - registerDialogOption

***

You can also make an Arrays.stream instead of calling ENUM per ENUM
F.e:

```JAVA
    public ModExample() {
        LoadQuest.registerQuest(e.getServer(), QuestApiMain.MOD_ID);
        LoadDialog.registerDialog(e.getServer(), QuestApiMain.MOD_ID);
        LoadDialogList.registerNPCDialogList(e.getServer(), QuestApiMain.MOD_ID);
        LoadTagDialogList.registerNPCTagDialogList(e.getServer(), QuestApiMain.MOD_ID);
    }

    @Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
    public static class ClientModExample {

        @SubscribeEvent
        public static void registerEnumValues(PlayerEvent.PlayerLoggedInEvent e){
            if(e.getEntity().equals(Minecraft.getInstance().player)){
                Arrays.stream(EnumGoalType.values()).forEach(QuestTemplateRegistry::registerTargetType);
            }
        }
    }
```


**Note: RegisterTargetType needs to be inside Dist.CLIENT