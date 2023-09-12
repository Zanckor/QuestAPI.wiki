# Adding Additional Fields to JSON Files (For Mod Developers)

If you're a mod developer and need to include additional fields in your JSON files to extend the capabilities of your mod, you can use the "additionalFields" feature. This allows you to add various types of data, such as integers, doubles, strings, lists, and even custom objects, to goals, requirements, rewards, and other sections of your JSON files.

Here are the available additional fields:

1. **additionalIntegerData**: Accepts an Integer value.

2. **additionalDoubleData**: Accepts a Double value.

3. **additionalStringData**: Accepts a String value.

4. **additionalListData**: Accepts a List of values of any type.

However, there's a special field called "additionalClassData" that can accept an Object. This means you can create your custom class and use it to include additional data in your JSON files. This provides flexibility for adding complex or custom data structures to your quests, dialogs, and other elements.

For example, you can define your custom class and use it in your JSON file like this:

```json
{
  "id": "custom_quest",
  "title": "Custom Quest",
  "goals": [
    {
      "type": "COLLECT",
      "target": "minecraft:diamond",
      "amount": 5,
      "additionalClassData": {
        "customField1": "Value1",
        "customField2": 42
      }
    }
  ]
}
```

In the above example, the "additionalClassData" field is used to include custom fields defined by your custom class. This allows you to extend the capabilities of your JSON files to meet your mod's specific requirements.

Feel free to use these additional fields to enhance your JSON files with custom data as needed for your mod development.