If you want to create a new quest as a quest template to create your custom quest easily, first of all you need to create a quest type:

Create a new class that extends ForgeAbstractGoal or FabricAbstractGoal, like any example on on `example - handler - goaltype`.
After that you just need to add an handler method (Implementation of AbstractQuest), and do whatever you want.

***
 
## Kill Handler Example

```JAVA
public class KillGoal extends ForgeAbstractGoal {
    public void handler(ServerPlayer player, Entity entity, Gson gson, File file, UserQuest userQuest, int indexGoal, Enum questType) throws IOException {
        userQuest = (UserQuest) GsonManager.getJsonClass(file, UserQuest.class);
        UserGoal questGoal = userQuest.getQuestGoals().get(indexGoal);

        //Checks if killed entity equals to target and if it is, checks if current progress is more than target amount
        if (questGoal.getCurrentAmount() >= questGoal.getAmount() || !(questGoal.getTarget().equals(EntityType.getKey(entity.getType()).toString())))
            return;

        questGoal.incrementCurrentAmount(1);
        GsonManager.writeJson(file, userQuest);

        userQuest = (UserQuest) GsonManager.getJsonClass(file, UserQuest.class);
        super.handler(player, entity, gson, file, userQuest, indexGoal, questType);
    }

    @Override
    public void enhancedCompleteQuest(ServerPlayer player, File file, UserGoal userGoal) {

    }

    @Override
    public void updateData(ServerPlayer player, File file) throws IOException {
    }

    @Override
    public Enum getGoalType() {
        return KILL;
    }
}

```

In this example, I check every target on target list, and if last killed mob by player equals to target, I increment by 1 current target quantity.


***

## Displaying Custom Goal Targets

To display your custom goal targets correctly, create a custom target type class that extends AbstractTargetType.

After that you just need to add an handler method, target method and renderTarget method (Implementation of AbstractTargetType).

First handler returns how you wanna it look like on HUD or QuestLog screen. ```Cow 0/1```
Handler method needs to return an MutableComponent. - REQUIRED

Example from EntityTargetType:
```JAVA
    @Override
    public MutableComponent handler(String resourceLocationString, UserGoal goal, Player player, ChatFormatting chatFormatting, ChatFormatting chatFormatting1) {
        EntityType<?> translationKey = ForgeRegistries.ENTITY_TYPES.getValue(new ResourceLocation(resourceLocationString));

        return MCUtilClient.formatString(properNoun(I18n.get(translationKey.getDescriptionId())), " " + goal.getCurrentAmount() + "/" + goal.getAmount(),
                chatFormatting, chatFormatting1);
    }
```


Target returns only the translationKey actually translated. - OPTIONAL

```JAVA
    @Override
    public String target(String resourceLocationString) {
        EntityType<?> translationKey = ForgeRegistries.ENTITY_TYPES.getValue(new ResourceLocation(resourceLocationString));

        return properNoun(I18n.get(translationKey.getDescriptionId()));
    }
```

renderTarget is used for render the target in Screens. F.e. Iron Ingot 0/1 (Ingot Render) - OPTIONAL

```JAVA
    @Override
    public void renderTarget(PoseStack poseStack, int xPosition, int yPosition, double size, double rotation, UserGoal goal, String resourceLocationString) {
        EntityType<?> entityType = ForgeRegistries.ENTITY_TYPES.getValue(new ResourceLocation(resourceLocationString));
        //When goal completed, apply a rotation to render
        rotation = goal.getCurrentAmount() >= goal.getAmount() ? rotation : 0;

        MCUtilClient.renderEntity(
                xPosition + 5, yPosition + 4, 5,
                rotation * 5, (LivingEntity) entityType.create(Minecraft.getInstance().level), poseStack);
    }
```


***

## Registering Custom Enums

Create your custom EnumClass that implements IEnumQuestGoal, and inside create another EnumTargetType that implements IEnumTargetType, to register your GoalType + TargetType:

```JAVA
public enum YourEnumGoalType implements IEnumQuestGoal{
   YOUR_ENUM_GOAL_TYPE(new YourCustomGoalHandler());

    AbstractGoal goal;
    EnumGoalType(AbstractGoal abstractGoal) {
        this.goal = abstractGoal;
        registerEnumGoal(this.getClass());
    }

    @Override
    public AbstractGoal getQuest() {
        return goal;
    }


    public enum EnumTargetType implements IEnumTargetType{
        TARGET_TYPE_YOUR_ENUM_GOAL_TYPE(new YourTargetTypeClass());

        AbstractTargetType targetType;
        EnumTargetType(AbstractTargetType targetType) {
            this.targetType = targetType;
            registerTargetType(this.getClass());
        }

        @Override
        public AbstractTargetType getTargetType() {
            return targetType;
        }
    }
}
```

**Note: TargetType enums needs to be TARGET_TYPE_ + GoalTypeEnum

***

## Handling Custom Goal Events

Create an event to handle your custom goal events, such as when an entity is killed. Use the appropriate Forge/Fabric event to trigger your custom goal handler code.

Forge Example: 

```JAVA
@Mod.EventBusSubscriber(modid = QuestApiMain.MOD_ID, bus = Mod.EventBusSubscriber.Bus.FORGE)
public class KillEvent {
    @SubscribeEvent
    public static void killQuest(LivingDeathEvent e) throws IOException {
        if (!(e.getSource().getEntity() instanceof ServerPlayer player) || player.level.isClientSide) return;

        ServerHandler.questHandler(KILL, player, e.getEntity());
    }
}
```

Fabric Example:

```JAVA
public static void killQuest(){
   ServerEntityCombatEvents.AFTER_KILLED_OTHER_ENTITY.register((world, entity, killedEntity) -> {
     if (!(entity instanceof ServerPlayer player)) return;

     NetworkServerHandler.questHandler(KILL, player, killedEntity);
   }
}
```

***

## Using Your Custom Goal Type

In your quest JSON files, use your custom goal type by specifying it in the "goals" section like this:

```
  "goals": [
    {
      "type": "YOUR_ENUM",
      "target": "X",
      "amount": X
    }
  ]
```