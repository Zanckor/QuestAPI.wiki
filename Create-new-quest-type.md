If you want to create a new quest as a quest template to create your custom quest easily, first of all you need to create a quest type:

Create a new class that extends AbstractQuest, like any example on on `example - handler - goaltype`.
After that you just need to add an handler method (Implementation of AbstractQuest), and do whatever you want.


***
 
## Kill Handler Example

```JAVA
public class KillHandler extends AbstractQuest {

    public void handler(Player player, Gson gson, File file, ClientQuestBase playerQuest) throws IOException {

        for (int targetIndex = 0; targetIndex < playerQuest.getQuest_target().size(); targetIndex++) {
            ClientQuestBase killPlayerQuest = MCUtil.getJsonClientQuest(file);

            if (killPlayerQuest.getTarget_current_quantity().get(targetIndex) >= killPlayerQuest.getTarget_quantity().get(targetIndex) || !(killPlayerQuest.getQuest_target().get(targetIndex).equals(player.getLastHurtMob().getType().getDescriptionId()))) {
                continue;
            }

            FileWriter killWriter = new FileWriter(file);
            gson.toJson(killPlayerQuest.incrementProgress(killPlayerQuest, targetIndex), killWriter);
            killWriter.flush();
            killWriter.close();
        }

        SendQuestPacket.TO_CLIENT(player, new QuestTracked(MCUtil.getJsonClientQuest(file)));
        CompleteQuest.completeQuest(player, gson, file);
    }
}
```

In this example, I check every target on target list, and if last killed mob by player equals to target, I increment by 1 current target quantity.


***

To display correctly your goal in screen, you need to make YourCusomTargetType.class, so it won't look like ```entity.minecraft.cow 0/1```.

You need to make a new class that extends AbstractTargetType, like any example on `example - handler - targettype`.
After that you just need to add an handler method, target method and renderTarget method (Implementation of AbstractTargetType).

First handler returns how you wanna it look like on HUD or QuestLog screen. ```Cow 0/1```
Handler method needs to return an MutableComponent. - REQUIRED

Example from EntityTargetType:
```JAVA
    @Override
    public MutableComponent handler(String resourceLocationString, UserGoal goal, Player player, ChatFormatting chatFormatting, ChatFormatting chatFormatting1) {
        //Get translationKey f.e. entity.minecraft.cow
        EntityType<?> translationKey = ForgeRegistries.ENTITY_TYPES.getValue(new ResourceLocation(resourceLocationString));

        //Creates a new MutableComponent of translated Key (Cow) + Current amount (Whatever quantity have player done) + Amount (Quantity needed to complete quest)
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


After that, you need to create your custom EnumClass implementing IEnumQuestGoal, and inside create another EnumTargetType implementing IEnumTargetType, to register your GoalType + TargetType:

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

Finally, you need to create an event to run your GoalHandler, so it can increment the progress.
You just need to check what event should you put to run the code. F.e. If is kill related goal, it should run every time an entity dies.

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


***

Now you can use your own GoalType inside your quests.
Just create a .json and inside goals - type, put your ENUM:

```
  "goals": [
    {
      "type": "YOUR_ENUM",
      "target": "X",
      "amount": X
    }
  ]
```