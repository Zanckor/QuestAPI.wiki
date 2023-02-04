If you want to create a new quest as a quest template to create your custom quest easily, first of all you need to create a quest type:

Create a new class that extends AbstractQuest, like QuestTypeHandler on `example - handler - questtype`.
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


After that, you need to create your custom EnumClass, and register your Quest Type:

```JAVA
    public static void initialize() {
        TemplateRegistry.registerQuestTemplate(YourEnumClass.QUEST_TYPE, new YourCustomHandler());
    }
```


***

Next of that, you need to put your enum value from `YourEnumClass.QUEST_TYPE` on "quest_type", inside of your quest.json.
