# Quest with template

Since you want to create a quest based on a created template, you just need to add a json file on quest resource location.

## Structure explained:

* **ID**: Unique string to identify your quest, it hae to be the same that json name without .json extension. Cannot have spaces

* **Title**: Whatever title you want to be displayed on quest log and quest tracked screens. They can have spaces

* **Quest_Type**: Type of your quest, you can take a look on `example - questtype - ClassHandler` to check what each handler does. Quest types:
>  - INTERACT_ENTITY
>  - KILL
>  - MOVE_TO
>  - COLLECT


* **Quest_Target**: It's a List of strings, it determines what a player have to do to complete a quest. Depending on what type of quest you want, you need to put different type of strings:
>  - Entity target: "entity.namespace.entity" | "entity.minecraft.cow"
>  - Item target: "namespace:item" | "minecraft:iron_ingot"
>  - Coords (MOVE_TO): "X", "Y", "Z" (Strings)



* **Target_Quantity**: As the Quest_Target, it's a List, but you need to specify the quantity (in order) to complete your quest

* **hasTimeLimit**: Boolean, determines if you want to have a timer on your quest

* **timeLimitInSeconds**: Integer of how long your time limit is. (In case of PROTECT_ENTITY quest, it's set to put the amount of time player needs to protect entity)

* **Requirements_Type**: Similar to Quest_Type, on default there's only XP requirement.

* **Requirements_Min/Max**: Determines the requirements (minimum and maximum).

* **Reward_Type**: Similar to Quest_Type, on default there's only ITEM reward, on complete quest whatever you put in this, is the reward player will get.

* **Reward**: List of rewards, for ITEM reward type needs to have this structure "namespace:item" / "minecraft:coal"

* **Reward_Quantity**: As the Target_Quantity, it's a List of how much quantity of reward player will get.



## Structure example: 
```{
  "id": "collect_items",
  "title": "Collect items",
  "hasTimeLimit": false,
  "timeLimitInSeconds": 0,
  "goals": [
    {
      "type": "COLLECT",
      "target": "minecraft:iron_ingot",
      "amount": 1
    },
    {
      "type": "COLLECT",
      "target": "minecraft:gold_ingot",
      "amount": 1
    },
    {
      "type": "KILL",
      "target": "minecraft:pig",
      "amount": 1
    }
  ],
  "rewards": [
    {
      "type": "ITEM",
      "tag": "minecraft:coal",
      "amount": 64
    }
  ],
  "requirements": [
    {
      "type": "XP",
      "requirements_min": 0,
      "requirements_max": 10
    }
  ]
}
```

# Resource Locations

## Quest (.json)
Quest files that will be used by the server as template to give quests have to go in `resources/data/<modid>/quest`.