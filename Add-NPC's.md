If you want a way to player read dialogs with NPC's I will make a registry entity to ease the registration, but for now you can use this example:


## NPC Quest Example

```JAVA
public class NPCEntity extends Cat {

    //MODID + . + QuestID
    private String dialogID = "questapi.collect_items_dialog";

    public NPCEntity(EntityType<? extends Cat> entityType, Level level) {
        super(entityType, level);
        this.setInvulnerable(true);

        this.setCustomName(Component.literal("Magic Cat"));
        this.setCustomNameVisible(true);
    }


    @Override
    public InteractionResult mobInteract(Player player, InteractionHand interactionHand) {
        //NEEDS TO BE SERVER SIDE
        if (!player.level.isClientSide && interactionHand.equals(InteractionHand.MAIN_HAND)) {
            try {
                StartDialog.loadDialog(player, dialogID, this);
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        }

        return super.mobInteract(player, interactionHand);
    }

    protected void registerGoals() {
        this.goalSelector.addGoal(0, new LookAtPlayerGoal(this, Player.class, 8.0F));
    }

    public static AttributeSupplier setAttributes() {
        return Mob.createMobAttributes()
                .add(Attributes.MAX_HEALTH, Integer.MAX_VALUE)
                .add(Attributes.MOVEMENT_SPEED, 0)
                .build();
    }
```