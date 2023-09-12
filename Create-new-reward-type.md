If you want create a new reward type to give player different type of rewards like command, teleport, etc... you need to create a YourReward class.

Create a new class that extends AbstractReward, then on your class add an handler method and your reward logic. 

***

## Item Reward Handler Example

```JAVA
public class CommandReward extends AbstractReward {
    @Override
    public void handler(Player player, ServerQuest serverQuest) throws IOException {
        for (int rewardIndex = 0; rewardIndex < serverQuest.getReward().size(); rewardIndex++) {
            String valueItem = serverQuest.getReward().get(rewardIndex);
            int quantity = serverQuest.getReward_quantity().get(rewardIndex);

            Item item = ForgeRegistries.ITEMS.getValue(new ResourceLocation(valueItem));
            ItemStack stack = new ItemStack(item, quantity);

            player.addItem(stack);
        }
    }
}
```
In this example, when player completes a quest, automatically earns the specified items on ServerQuest.json

***

## Register your Handler

Create your custom EnumClass that implements IEnumQuestReward.

```JAVA
public enum EnumQuestReward implements IEnumQuestReward {
    YOUR_REWARD_ENUM(new YourRewardClass());

    AbstractReward reward;

    EnumQuestReward(AbstractReward reward) {
        this.reward = reward;
        registerEnumReward(this.getClass());
    }

    @Override
    public AbstractReward getReward() {
        return reward;
    }
}
```

***

Now you can use your own RewardType inside your quests. Just create a .json and inside rewards - type, put your ENUM


