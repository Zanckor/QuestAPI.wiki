### Item Reward

The Item Reward type grants the player a specific item with a specified amount.

```JSON
{
  "type": "ITEM",
  "tag": "minecraft:iron_ingot",
  "amount": 1
}
```

***

### Command Reward

The Command Reward type executes a specific command.
> The amount in this reward does nothing.

> **Pro Tip:** @p execute the command for the player that have completed the quest.

```JSON
{
  "type": "COMMAND",
  "tag": "/tp @p 0 0 0",
  "amount": 1
}
```

***

### Loot Table Reward

The Loot Table Reward type provides loot from a specified loot table.
> The amount in this reward does nothing.

```JSON
{
  "type": "LOOT_TABLE",
  "tag": "minecraft:igloo_chest",
  "amount": 1
}
```

***

### XP Reward

The XP Reward type grants the player experience levels.

```JSON
{
  "type": "XP",
  "tag": "",
  "amount": 1
}
```

***

### Quest Reward

The Quest Reward type grants progress in a specified quest.
> The amount in this reward does nothing.

```JSON
{
  "type": "QUEST",
  "tag": "questapi.collect_items",
  "amount": 1
}
```