# WARNING - This feature is WIP


If you want to add translatable components to your quests or dialogs:

## For Quest Titles
Move to your quest.json and replace ```"title": "Your Title"``` with ```"title": "quest_name.modid.identifier"```    

![image](https://user-images.githubusercontent.com/47495541/235907665-855a759f-6cd3-40de-acf8-1468ed49ff02.png)

Then, inside your lang.json make your translatable component:

```"quest_name.modid.identifier": "Your title in whatever language you want"```   
![image](https://user-images.githubusercontent.com/47495541/235907570-3cf96212-580b-455f-96aa-ad6ae9c75676.png)

## For Goal Type
Used to render a specific text in QuestTracked screen or QuestLog like:  
![image](https://user-images.githubusercontent.com/47495541/235723443-eb3761ae-97be-4b2d-bafd-8d9aed5ab47f.png)


Move to your lang.json and put:  
```"quest_type.modid.translatable_name": "Your goal type name"```  

![image](https://user-images.githubusercontent.com/47495541/235907793-82978a2a-3a3c-46f2-ade4-9b6d22f533fb.png)


## For Dialog Text
Inside your dialog.json, go to "dialogText" field and use replace it with:
```"dialogText": "dialog_text.modid.file_name.identifier"```

![image](https://user-images.githubusercontent.com/47495541/235910771-60f57a98-e1e1-4b4c-afb3-d06fc907c1b2.png)

Then, just go to your lang.json and translate it.

![image](https://user-images.githubusercontent.com/47495541/235912026-6405dca0-f0eb-4b83-89fc-70e5646d3d36.png)

Also, you can make translatable components for your dialog options, just replacing it by:
```"text": "dialog_text.modid.file_name.identifier.identifier"```

![image](https://user-images.githubusercontent.com/47495541/235930862-d622441d-1abf-41ba-af96-464893a87956.png)

