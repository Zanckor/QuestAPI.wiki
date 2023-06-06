# ONLY FOR MOD MAKERS


In order to make your .json files usable you need to register them.

***

To register your files, first you need to know what type of file are you trying to load.
There are 4 different types: Quest, Dialog, NPCDialogList, NPCTagDialogList.

* Quest - Files located inside quest folder (LoadQuest#registerQuest)
* Dialog - Files located inside dialog folder (LoadDialog#registerDialog)
* NPCDialogList - Files located inside npc/entity_type_list (LoadDialogList#registerNPCDialogList)
* NPCTagDialogList - Files located inside npc/compound_tag_list (LoadTagDialogList#registerNPCTagDialogList)

***

All registries have same parameters, MinecraftServer and YOUR modid.

*You can check an example inside ModExample.java, in dev.zanckor.example

![image](https://user-images.githubusercontent.com/47495541/234673941-67f1954e-cc47-4f84-a046-6708b8e81325.png)
