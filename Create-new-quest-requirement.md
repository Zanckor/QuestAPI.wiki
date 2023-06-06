If you need to create a requirement type, like conditionals, capability requirements, location, world time... you need to create a new class that extends AbstractQuestRequirement.

***

## XP Requirement Handler Example

```JAVA    @Override
    public boolean handler(Player player, ServerQuest serverQuest, int requirementIndex) throws IOException {
        ServerRequirement requirement = serverQuest.getRequirements().get(requirementIndex);
        if (player.experienceLevel < 0) player.experienceLevel = 0;

        boolean hasReqs = player.experienceLevel >= requirement.getRequirements_min() && player.experienceLevel <= requirement.getRequirements_max();

        if (!hasReqs) {
            player.sendSystemMessage(Component.literal("Player " + player.getScoreboardName() + " doesn't have the requirements to access to this quest"));
            player.sendSystemMessage(Component.literal("Minimum: " + requirement.getRequirements_min()));
            player.sendSystemMessage(Component.literal("Maximum: " + requirement.getRequirements_max()));
        }

        return hasReqs;
    }
```

***

After that, you need to create your custom EnumClass implementing IEnumQuestRequirement:

```JAVA
public enum EnumQuestRequirement implements IEnumQuestRequirement {
    YOUR_REQUIREMENT_ENUM(new YourRequirementClass());

    AbstractQuestRequirement questRequirement;

    EnumQuestRequirement(AbstractQuestRequirement abstractQuestRequirement) {
        questRequirement = abstractQuestRequirement;
        registerEnumQuestReq(this.getClass());
    }

    @Override
    public AbstractQuestRequirement getRequirement() {
        return questRequirement;
    }
}

```

***

**Note that this only works with quest requirement, not dialog, even if the player dont has the requirements will be able to read the dialog unless you add a dialog requirement.**