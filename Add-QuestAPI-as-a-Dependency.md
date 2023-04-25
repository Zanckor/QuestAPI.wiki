## If you want to add QuestAPI as a Dependency to use inside your mod there is an example:


### Step 1. Enable the retrieval of Cloudsmith hosted packages via Gradle
Add this piece of code wherever inside your build.gradle:

```
repositories {
  maven {
    url "https://dl.cloudsmith.io/public/questapi/QuestAPI/maven/"
  }
}
```

### Step 2. Add my dependency to your build.gradle:

```
dependencies {
  implementation fg.deobf('net.zanckor.questapi:QuestAPI:version')
}
```

You need to change "version" to whatever version you wanna add.

F.e. ```  implementation fg.deobf('net.zanckor.questapi:QuestAPI:1.3.0-1.19') ```


How can I check what version I need to put?
Go to CurseForge or Modrinth and check jar's name.

### CurseForge
![image](https://user-images.githubusercontent.com/47495541/233852513-e50f60b8-e09a-44e7-8e28-22f97abdd2dd.png)

### Modrinth
![image](https://user-images.githubusercontent.com/47495541/233852481-adbf84bc-29d7-46f8-b3df-9d0fb28c0b5d.png)

***

## How to solve common problems

If your console is returning an obf problem or can't find mapped-official, re-run build.gradle with this implementation ```implementation 'net.zanckor.questapi:QuestAPI:1.3.0-1.19'```

If you fail to initialize MinecraftForge api, go to your user profile and delete folders ".m2" and ".gradle"
 
![image](https://user-images.githubusercontent.com/47495541/234285009-f6c029bf-c02a-4638-87db-6da74f60bc7b.png)
