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
        //Since GoalType enums also contains TargetType, it is done on other way.
        Arrays.stream(EnumGoalType.values()).forEach(enumGoalType -> {
            QuestTemplateRegistry.registerQuest(enumGoalType);
            QuestTemplateRegistry.registerTargetType(enumGoalType);
        });
        
        Arrays.stream(EnumQuestReward.values()).forEach(QuestTemplateRegistry::registerReward);
        Arrays.stream(EnumQuestRequirement.values()).forEach(QuestTemplateRegistry::registerQuestRequirement);
        Arrays.stream(EnumDialogReq.values()).forEach(QuestTemplateRegistry::registerDialogRequirement);
        Arrays.stream(EnumDialogOption.values()).forEach(QuestTemplateRegistry::registerDialogOption);
    }
```