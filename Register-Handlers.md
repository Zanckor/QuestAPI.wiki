When you have finished creating your Handlers correctly, to use them you need to register the Enums and Classes.
Since all regsitry is done inside the ENUMs you just need to call them.

Inside your MAIN constructor. you need to call the registries:

```JAVA
public MainConstructor(){
    Arrays.stream(YourEnumClass.values()).forEach(QuestTemplateRegistry::registerX);
}
```

You need to replacce YourEnumClass with your class, and registerX depending what are you trying to register:

GoalType - registerQuest
TargetType - registerTargetType
QuestReward - registerReward
QuestRequirement - registerQuestRequirement
DialogRequirement - registerDialogRequirement
DialogOption - registerDialogOption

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

***

If you only want to register a single ENUM you can do this:

```JAVA
    public ModExample() {
        QuestTemplateRegistry.registerQuest(YourEnumType.ENUM);
    }
```