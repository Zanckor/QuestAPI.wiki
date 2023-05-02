# WARNING - This feature is WIP


If you want to add translatable components to your quests or dialogs:

## For Quest Titles
Move to your quest.json and replace ```"title": "Your Title"``` with ```"title": "quest_name.modid.identifier"```  
_F.e: ```"title": "quest_name.questapi.collect_items"```_

Then, inside your lang.json make your translatable component:

```"quest_name.modid.identifier": "Your title in whatever language you want"``` 
_F.e: ```"quest_name.questapi.collect_items": "Collect Items"```_

## For Goal Type
Used to render a specific text in QuestTracked screen or QuestLog like:  
![image](https://user-images.githubusercontent.com/47495541/235723443-eb3761ae-97be-4b2d-bafd-8d9aed5ab47f.png)


Move to your lang.json and put:  
```"quest_type.modid.translatable_name": "Your goal type name"``` F.e: _```"quest_type.questapi.interact_entity": "Interact with entity"```_