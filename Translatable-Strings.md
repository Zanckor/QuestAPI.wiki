## Adding Translatable Components to Quests and Dialogs in QuestAPI

If you want to make your quests and dialogs more accessible and user-friendly by adding translatable components, follow these steps:

### For Quest Titles

1. In your `quest.json`, replace the `"title"` field like this:
   ```json
   "title": "quest_name.modid.X"

![image](https://user-images.githubusercontent.com/47495541/235907665-855a759f-6cd3-40de-acf8-1468ed49ff02.png)

1. Inside your lang.json make your translatable component:

```JSON
"quest_name.modid.name_id": "Your title in whatever language you want"
```

![image](https://user-images.githubusercontent.com/47495541/235907570-3cf96212-580b-455f-96aa-ad6ae9c75676.png)

## For Goal Type

1. Used to render a specific text in QuestTracked screen or QuestLog like:  
![image](https://user-images.githubusercontent.com/47495541/235723443-eb3761ae-97be-4b2d-bafd-8d9aed5ab47f.png)


Move to your lang.json and put:  
```"quest_type.modid.X": "Your goal type name"```  

![image](https://user-images.githubusercontent.com/47495541/235907793-82978a2a-3a3c-46f2-ade4-9b6d22f533fb.png)


## For Dialog Text
1. Inside your dialog.json, go to "dialogText" field and use replace it with:
```JSON
"dialogText": "dialog_text.modid.file_name.X"
```

![image](https://user-images.githubusercontent.com/47495541/235910771-60f57a98-e1e1-4b4c-afb3-d06fc907c1b2.png)

Also, you can make translatable components for your dialog options, just replacing it by:
```JSON
"text": "dialog_text.modid.file_name.X.Y"
```

![image](https://user-images.githubusercontent.com/47495541/235938565-f6153fca-7a57-4fa3-895b-63daa8855e84.png)

Then, just go to your lang.json and translate it.

![image](https://user-images.githubusercontent.com/47495541/235938170-865c8735-57a1-4657-b39c-bec91113ff16.png)