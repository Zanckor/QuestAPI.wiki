# Create quests and dialogs data driven

Since you dont have a mod to add your own templates, you're just able to use QuestAPI templates (Or others if you have another mod dependient to QuestAPI)

The quest json structure is already explained in ["Create quest with template"](https://github.com/Zanckor/QuestAPI/wiki/Create-quest-with-template). Same to dialog json structure in [Create dialog](https://github.com/Zanckor/QuestAPI/wiki/Create-dialog) so you just need to add your json to datapack folder.

You need to keep next folder structure:

![image](https://user-images.githubusercontent.com/47495541/225716596-d822116b-6cd5-497a-8151-7eb4f42c5597.png)

***

It needs to be located, like all datapacks, inside saves, in whatever world you wanna be loaded.
Then, create a folder where datapack will be stored, in this case it is called "questapi_datapack", you can call it however you want.
After that, inside "data" folder, create a folder where questapi jsons will be stored. Note that if you name this "example_datapack", quests will be renamed to example_datapack_your_quest.json. Then, just create questapi folder, it needs to be exactly "questapi".

Finally, data-driven jsons are stored inside questapi folder. For dialogs and quests, you just need to name them like the image above and put your jsons.

Npc folder is explained in:
  * [Create quest with template](https://github.com/Zanckor/QuestAPI/wiki/Create-quest-with-template)
  * [Create dialog with template](https://github.com/Zanckor/QuestAPI/wiki/Create-dialog)
