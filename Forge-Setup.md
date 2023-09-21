# Adding QuestAPI as a Dependency (Forge)

If you want to include QuestAPI as a dependency in your Forge mod, follow these steps:

## Step 1: Enable the retrieval of Cloudsmith hosted packages via Gradle

Add the following code to your `build.gradle`:

```gradle
repositories {
  maven {
    url "https://dl.cloudsmith.io/public/questapi/QuestAPI_Forge/maven/"
  }
}
```

## Step 2: Add QuestAPI as a Dependency

Include QuestAPI in your 'build.gradle' dependencies and replace "version" with the specific version you want. For example:

```gradle
dependencies {
  implementation fg.deobf('net.zanckor.questapi:forge:${mod_version}-${minecraft_version}')
  implementation fg.deobf('net.zanckor.questapi:common:${mod_version}-${minecraft_version}')
}
```

Make sure to replace ${mod_version} and ${minecraft_version} with the appropriate version numbers.

F.e. 
```gradle
  implementation fg.deobf('net.zanckor.questapi:forge:1.4.0-1.20.1')
  implementation fg.deobf('net.zanckor.questapi:common:1.4.0-1.20.1')
```

You can typically find the required version by checking the name of the JAR file on CurseForge or Modrinth.

### CurseForge
![image](https://user-images.githubusercontent.com/47495541/233852513-e50f60b8-e09a-44e7-8e28-22f97abdd2dd.png)

### Modrinth
![image](https://user-images.githubusercontent.com/47495541/233852481-adbf84bc-29d7-46f8-b3df-9d0fb28c0b5d.png)

***

## Troubleshooting Common Issues

If you encounter issues while initializing the MinecraftForge API, you can try the following steps:
 
1. Delete the following folders in your user profile:
> .m2
> .gradle

![image](https://user-images.githubusercontent.com/47495541/234285009-f6c029bf-c02a-4638-87db-6da74f60bc7b.png)

These steps should help resolve common problems with setting up QuestAPI as a dependency for your mod. If you need further assistance or encounter any issues, feel free to seek help on the QuestAPI community forums or Discord channel.

