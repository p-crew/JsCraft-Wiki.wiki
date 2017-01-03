# JsCraft

***

## Introduction
JsCraft is a modding API for Minecraft that wraps around Forge and allows users to create mods in JavaScript. It is designed to be easy to use and is ideal for those who have just started to learn programming.

***

## Installation
Currently you need to be a beta tester to have access to the mod (apply [here](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/modification-development/2692696-minecraft-forge-javascript-api-beta-testers-needed)). Once you've obtained the beta pack, you'll need to do the following:
* Install Forge for Minecraft 1.8.9 (I'm using version 1.8.9-11.15.1.1722).

* Edit the Forge profile with the profile editor to set the Java version to __JDK__ 1.8.0_91 or higher (like below)
* ### __Make sure that you install the JDK (development kit)__ and not the JRE (standard version). A working version can be found [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
![](http://i.imgur.com/xCq2JWj.png)

* Place the mod jar (currently _jscraft-0.2.0.1.jar_) into the Forge mods folder like below:
![](http://i.imgur.com/ldOwvLS.png)

* Run Minecraft Forge once to set up the necessary files for JsCraft. This should create a folder called _js_ in your Minecraft folder.

* Place whatever js mods you want in the _js/mods/_ folder. Make sure they're each in their own directory. For example (_Demo Mod_ and _test mod_ are both separate mods):
![](http://i.imgur.com/tzUuYVI.png)