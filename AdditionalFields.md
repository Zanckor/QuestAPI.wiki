Maybe you want to add additional fields that are not currently added to json files. Like, an array of strings, nbt, etc. So there's additionalFields for goals, requirements, rewards... 

***

Additional fields are:
* additionalIntegerData - Accept an Integer value
* additionalDoubleData - Accept a Double value
* additionalStringData - Accept a String value
* additionalListData - Accept a List of whatever value you want

But there is a special field called "additionalClassData". This field accept an Object, so you can create your own Class to be used there.