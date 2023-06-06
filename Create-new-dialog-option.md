To create a new dialog option that will give you more types of responses you need to create a XDialogHandler.

Create a new class that extends AbstractDialogOption, then on your class add an handler method and your option logic. 

***

## CloseDialog Handler Example

```JAVA
    @Override
    public void handler(Player player, NPCConversation dialog, int option_id, Entity npc) throws IOException {
        int currentDialog = LocateHash.currentDialog.get(player);
        NPCDialog.DialogOption option = dialog.getDialog().get(currentDialog).getOptions().get(option_id);

        if (option.getType().equals(EnumDialogOption.CLOSE_DIALOG.toString())) {
            SendQuestPacket.TO_CLIENT(player, new dev.zanckor.mod.common.network.message.dialogoption.CloseDialog());
        }
    }
```
In this example, It's sent a Packet to player to his close current screen.

***

After that, you need to create your custom EnumClass implementing IEnumDialogOption

```JAVA
public enum EnumDialogOption implements IEnumDialogOption {
    YOUR_OPTION_ENUM(new YourOptionClass());

    AbstractDialogOption dialogOption;

    EnumDialogOption(AbstractDialogOption abstractDialogOption) {
        dialogOption = abstractDialogOption;
        registerEnumDialogOption(this.getClass());
    }

    @Override
    public AbstractDialogOption getDialogOption() {
        return dialogOption;
    }
}
```

***

Finally, whenever you want to use your dialog option, just put as an String your **ENUM** on **TYPE** inside options.

```JSON
{
      "id": 0,
      "dialogTitle": "D. 1 - Init",
      "dialogText": "Hello adventurer, I need help with a task, would you help me?",
      "requirements": {
        "type": "QUEST",
        "global_id": "",
        "dialog_id": null,
        "quest_id": "recollect_items",
        "requirement_status": "NOT_OBTAINED"
      },
      "options": [
        {
          "text": "Example text",
          "type": "YOUR_OPTION",
          "global_id": "",
          "dialog": 0,
          "quest_id": ""
        }
      ]
    }

