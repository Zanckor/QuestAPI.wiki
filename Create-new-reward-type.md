To create a new reward type to give player different type of rewards like command, teleport, etc... you need to create a YourReward class.

Create a new class that extends AbstractReward, then on your class add an handler method and your reward logic. 

***

## Item Reward Handler Example

```JAVA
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
```
In this example, when player completes a quest, automatically earns the specified items on ServerQuest.json

***

After that, you need to create your custom EnumClass implementing IEnumQuestReward.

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

Finally, whenever you want to use your dialog option, just put as an String your **ENUM** on **REWARD** inside quest .json.

