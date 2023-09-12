### Collect Goal

Collect Goal requires players to gather a specific item.

```JSON
{
  "type": "COLLECT",
  "target": "minecraft:iron_ingot",
  "amount": 1
}
```

***

### Collect With NBT Goal

Collect With NBT Goal is similar to Collect Goal but you can specify the required Compound Tags for the item.

```JSON
{
      "type": "COLLECT_WITH_NBT",
      "target": "minecraft:iron_ingot",
      "amount": 1,
      "additionalClassData": {
        "display": "Iron"
      }
}
```

In ``additionalClassData`` goes the **Tags**.
The first field is the **Tag name**, while the second field is the **value**

***

### Kill Goal

Kill Goal involves defeating a specific type of entity.

```JSON
{
  "type": "KILL",
  "target": "minecraft:pig",
  "amount": 1
}
```

***

### XP Goal

XP Goal focuses on acquirings experience points (XP Levels)

```JSON
{
  "type": "XP",
  "target": "",
  "amount": 3
}
```

***

### Interact Entity Goal

Interact Entity Goal involves interacting with right click with an entity.
Don't matter which entity player interacts with meanwhile is the same entity type.

```JSON
{
      "type": "INTERACT_ENTITY",
      "target": "minecraft:pig",
      "amount": 1
}
```

***

### Move To Goal

Move To Goal requires the player to move to a specific coordinates. 
> **Important:** This goal has a 10x10x10 range, this means that if goal specify coordinates 100/100/100 will work if player is on 90/90/90

> **Pro Tip:** Target doesn't mean the coordinates, it is only the displayed text.

```JSON
{
      "type": "MOVE_TO",
      "target": "0 / 0 / 0",
      "amount": 1,
      "additionalListData": [0, 0, 0]
}
```