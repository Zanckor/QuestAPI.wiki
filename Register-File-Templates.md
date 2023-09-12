# Registering .JSON Files for Mod Makers

To make your .json files usable within your mod, you must register them properly. The registration process varies based on the type of file you are trying to load. 

There are four different file types: Quest, Dialog, NPCDialogList, and NPCTagDialogList. 
Below, we'll cover the registration process for each type.

## Quest Files

Quest files are located inside the quest folder, and you can register them using the LoadQuest#registerQuest method.

```JAVA 
LoadQuest.registerQuest(MinecraftServer server, String modid);
```

## Dialog Files

Dialog files are located inside the dialog folder, and you can register them using the LoadDialog#registerDialog method.

```JAVA 
LoadDialog.registerDialog(MinecraftServer server, String modid);
```

## NPCDialogList Files

NPCDialogList files are located inside the npc/entity_type_list folder, and you can register them using the LoadDialogList#registerNPCDialogList method.

```JAVA 
LoadDialogList.registerNPCDialogList(MinecraftServer server, String modid);
```

## NPCTagDialogList Files

NPCTagDialogList files are located inside the npc/compound_tag_list folder, and you can register them using the LoadTagDialogList#registerNPCTagDialogList method.

```JAVA 
LoadTagDialogList.registerNPCTagDialogList(MinecraftServer server, String modid);
```

All these registration methods have the same parameters: MinecraftServer and YOUR modid.
You can find an example of these registrations inside the ModExample.java file in the dev.zanckor.example package.

***

Here's an example of how the registration may look in your code:

```JAVA
LoadQuest.registerQuest(server, "your_modid");
LoadDialog.registerDialog(server, "your_modid");
LoadDialogList.registerNPCDialogList(server, "your_modid");
LoadTagDialogList.registerNPCTagDialogList(server, "your_modid");
```
