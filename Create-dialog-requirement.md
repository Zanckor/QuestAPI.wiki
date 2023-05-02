Similar to [quest requirement](https://github.com/Zanckor/QuestAPI/wiki/Create-new-quest-requirement), if you wanna create a dialog requirement, you need to create a new class that extends AbstractDialogRequirement.

***

## Dialog Read Requirement Handler Example

```JAVA
    @Override
    public boolean handler(Player player, ServerDialog dialog, int option_id) throws IOException {
        String requirement = dialog.getDialog().get(option_id).getRequirements().getType();

        if (requirement.equals(EnumRequirementType.DIALOG.toString())) {
            EnumRequirementStatusType requirementStatus = EnumRequirementStatusType.valueOf(dialog.getDialog().get(option_id).getRequirements().getRequirement_status());
            int dialog_requirement = dialog.getDialog().get(option_id).getRequirements().getDialogId();

            switch (requirementStatus) {

                case READ -> {
                    if (MCUtil.isReadDialog(player, dialog_requirement)) {
                        displayDialog(player, option_id, dialog);
                        return true;
                    }
                }

                case NOT_READ -> {
                    if (!MCUtil.isReadDialog(player, option_id)) {
                        displayDialog(player, option_id, dialog);
                        return true;
                    }
                }
            }
        }

        return false;
    }


    private void displayDialog(Player player, int dialog_id, ServerDialog dialog) throws IOException {
        LocateHash.currentDialog.put(player, dialog_id);
        SendQuestPacket.TO_CLIENT(player, new DisplayDialog(dialog, dialog_id, player));
    }
```

In this example, when player wants to change dialog with DialogOptions its checked if it have read or not an specific dialog on read-dialog's folder, inside player-data.

***

After that, you need to create your custom EnumClass implementing IEnumDialogReq

```JAVA
public enum EnumDialogReq implements IEnumDialogReq {
    YOUR_REQUIREMENT_ENUM(new YourRequirementClass());


    AbstractDialogRequirement dialogRequirement;
    EnumDialogReq(AbstractDialogRequirement abstractDialogRequirement) {
        dialogRequirement = abstractDialogRequirement;
        registerEnumDialogReq(this.getClass());
    }

    @Override
    public AbstractDialogRequirement getDialogRequirement() {
        return dialogRequirement;
    }
}

```

***

**Note that this only works with dialog requirement, not quest, even if the player dont has the requirements will be able to obtain the quest with other methods like commands.**